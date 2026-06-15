# Developer Manual: Subsystems And Algorithms

Part of the [Developers Guide](Developers-Guide).

## 10. Subsystem Deep Dives

### 10.1 Navigation Subsystem

Main files:

- `src/ui_ws/launch/navigation.launch.py`
- `src/ui_ws/config/nav2_params.yaml`
- `src/next_nav2_controller/src/next_nav2_controller.cpp`
- `src/next_ros2ws_core/src/navigation_arbitrator.py`
- `src/next_ros2ws_core/src/zone_manager.py`
- `nav2_velocity_smoother` (Standard Nav2 node)

Flow:

1. Public requests enter through `navigation_arbitrator`.
2. `zone_manager` translates semantic zone/path requests into Nav2 goals.
3. `zone_manager` pushes dynamic speed limits to `velocity_smoother` via `/velocity_smoother/set_parameters`.
4. Nav2 `planner_server` and `controller_server` execute.
5. `NextNav2Controller` computes `cmd_vel`.
6. `velocity_smoother` shapes the command for acceleration/jerk and enforces the current speed limit.
7. `twist_mux` and `safety_controller` handle command arbitration and gating.

Developer note:

- `zone_manager` is not a thin wrapper over Nav2. It adds path segmentation, per-waypoint actions, shelf checks, pre-alignment, insertion takeover, and retry behavior.
- **Dynamic Speed Smoothing**: Instead of relying on Nav2's internal speed limiting (which can be jerky), the system uses the `velocity_smoother` as a global governor. `zone_manager` monitors the current zone and updates the smoother's parameters in real-time.

#### 10.1.1 Navigation Arbitration — Preventing Goal Races

`navigation_arbitrator.py` owns all outbound Nav2 goal submissions. Its purpose is to prevent concurrent or stale goals from reaching the action server simultaneously.

Key design decisions:

- Uses a dedicated callback group (`ReentrantCallbackGroup`) so that incoming service calls never block the ROS executor while a goal is in flight.
- Maintains a single active goal handle internally — any new goal request cancels the previous before accepting the new one.
- `zone_manager` submits through the arbitrator rather than calling Nav2 directly, so all goal lifecycle events pass through one serialization point.
- Callers receive a failure response immediately if the arbitrator is in a transitional state (canceling previous goal) and cannot accept yet.

This design eliminates the orphan-goal race that would otherwise occur when a stop request arrives while Nav2 is mid-execution.

---

### 10.2 Mission Sequencer

Main files:

- `src/next_ros2ws_core/src/mission_manager.py`
- `src/next_ros2ws_core/src/action_registry.py`
- `src/next_ros2ws_core/src/db_manager.py`

#### 10.2.1 State Machine

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> RUNNING : StartSequence(zones[])\nzones validated, progress=0, token++

    RUNNING --> RUNNING : goal succeeded → post-arrival\nthen dispatch next zone
    RUNNING --> COMPLETED : goal succeeded AND last zone
    RUNNING --> INTERRUPTED : E-STOP received\nreason=estop, pending_resume=True
    RUNNING --> INTERRUPTED : Manual stop\nreason=manual, pending_resume=True
    RUNNING --> INTERRUPTED : Goal failure\nreason=nav_failed or action_failed
    RUNNING --> PAUSED : Node restart detected\nreason=restart

    INTERRUPTED --> RUNNING : ResumeMission\ntoken++, dispatch next zone
    PAUSED --> RUNNING : ResumeMission\ntoken++, dispatch next zone

    INTERRUPTED --> IDLE : ClearMissionState\ngoal canceled, token++
    PAUSED --> IDLE : ClearMissionState\ngoal canceled, token++
    RUNNING --> IDLE : ClearMissionState\ngoal canceled, token++
    COMPLETED --> IDLE : ClearMissionState
```

State derivation is computed, not stored directly. From `_mission_state_locked()`:

| Condition | Reported State |
|-----------|---------------|
| `running == True` | `RUNNING` |
| `interrupted_by` is set | `INTERRUPTED` |
| `pending_resume == True` | `PAUSED` |
| `progress >= len(data)` and no pending | `COMPLETED` |
| otherwise | `IDLE` |

#### 10.2.2 Token Race-Prevention Pattern

Every long-running callback captures the token at entry:

```python
token = self._mission_token
# ... async work ...
if token != self._mission_token:
    return  # stale — a new mission started or was cleared
```

Token is incremented on:
- `StartSequence` — prevents any pre-existing callback from advancing the new mission
- `ResumeMission` — same guarantee on resume
- `ClearMissionState` — invalidates all in-flight callbacks immediately

**Known limitation (Bug 4):** The token is checked at goal dispatch and again during execution, but there is a narrow window between Nav2 goal acceptance and the first in-execution token check where a `ClearMissionState` call could theoretically leave an orphan Nav2 goal running one step. See the Debugging manual for mitigation.

#### 10.2.3 Zone Post-Arrival Sequence

After a navigation goal succeeds, the mission manager executes post-arrival logic before advancing `progress`:

```
1. Load zone_meta + action_point_config from SQLite
2. If action == "charge":
       Wait for charge_duration (seconds from config)
3. If recognize == True:
       Run shelf recognition workflow (see §10.5)
4. If action is configured:
       Execute action via action_registry
       Wait for completion or timeout
5. progress += 1
6. Persist state to SQLite (mission_state table)
7. If progress < len(zones): dispatch next zone
   Else:                     transition to COMPLETED
```

#### 10.2.4 Persistence Model

Every state change is written to the `mission_state` table in `~/DB/robot_data.db` via `db_manager.save_mission_state()`.

On node restart:
- State is loaded from SQLite via `_load_state_from_database()`.
- Legacy fallback: if the database row is empty, reads from `~/mission_state.yaml` (deprecated path) and migrates to the database.
- A `running=True` state loaded from DB is treated as if the node restarted mid-mission — the mission transitions to `PAUSED` (`pending_resume=True`, `interrupted_by=''`), awaiting an explicit `ResumeMission`.

---

### 10.3 Map And Editor Subsystem

Main files:

- `src/next_ros2ws_core/src/map_manager.py`
- `src/next_ros2ws_core/src/map_layer_manager.py`
- `src/next_ros2ws_core/src/map_editor_manager.py`
- `src/next_ros2ws_core/src/map_dotted_truth.py`
- `src/next_ros2ws_core/src/map_dotted_truth_worker.py`
- `src/next_ros2ws_web/src/dotted_map.py`

Division of responsibility:

- `map_manager`: upload, import, select active map.
- `map_layer_manager`: DB-backed filter object storage (keepout shapes, speed zones).
- `map_editor_manager`: staging and export of edited maps.
- `map_dotted_truth.py`: keeps dotted/source map metadata coherent — freshness checking and subprocess dispatch.
- `map_dotted_truth_worker.py`: the actual grid-quantized dot overlay renderer, run as a subprocess.
- `next_ros2ws_web/dotted_map.py`: sophisticated dotted-render algorithm for UI presentation (Hough-based wall extraction, clustering, snapping, deduplication, bridging).

#### 10.3.1 Dotted Truth Generation Pipeline

**Generator ID:** `grid-quantized-dots-v1`

**Trigger:** `map_manager._ensure_dotted_truth()` is called on every map load.

```
1. Build plan: identify source PGM path and output path
2. Freshness check:
       Does dotted image exist?
       AND mtime(dotted) >= mtime(source)?
       AND metadata block matches?
   → If fresh: skip
   → If stale: continue
3. Spawn map_dotted_truth_worker.py as a subprocess
4. Worker generates the grid-quantized dot overlay PGM
5. Update map YAML: add/update next_dotted_truth metadata block
```

The resulting map YAML block looks like:

```yaml
next_dotted_truth:
  enabled: true
  generator: grid-quantized-dots-v1
  source_image: original.pgm
  image: original_dotted_truth.pgm
```

**Python interpreter resolution order** (for the worker subprocess):

1. `NEXT_DOTTED_MAP_PYTHON` environment variable
2. `NEXT_DOTTED_MAP_VENV` environment variable
3. `.dotted_map_venv` in workspace root
4. System `python3`

**Important: the dotted overlay is display-only.** It does not affect SLAM, Nav2 costmaps, or navigation in any way. SLAM and navigation always use the original occupancy PGM.

**Discrepancy to note:** All quality presets (`balanced`, `speed`, `quality`) resolve to the same internal `_CLEAN_PRESET`. The parameter is accepted for API compatibility but has no effect on rendering output.

---

### 10.4 Robot Profile And Deployment Subsystem

Main files:

- `src/next_ros2ws_web/src/ros_bridge.py`
- `src/next_ros2ws_web/src/next_ops.py`
- `src/ui_ws/config/robot_profiles/*.yaml`

Capabilities:

- CRUD for robot profiles.
- Robot-model editor based on simplified link/shape schema.
- URDF/Xacro generation and validation.
- Footprint editing.
- **Enhanced Nav2 Parameter Synchronization**: Curated parameters (Cruise Speed, Turn Speed, Accel) are synchronized across `nav2_params.yaml`, `robot.yaml` (for teleop/zone_manager defaults), and runtime ROS parameters.
- Deployment snapshots and rollback.
- Bringup smoke wizard.

This subsystem is powerful but heavily concentrated inside `RosBridge`, which is a maintainability risk.

---

### 10.5 Shelf Detection And Docking Subsystem

Main files:

- `src/next2_shelf_simple/next2_shelf_simple/shelf_detector.py`
- `src/next2_shelf_simple/next2_shelf_simple/shelf_geometric_refiner.py`
- `src/next2_shelf_simple/next2_shelf_simple/shelf_docking.py`
- `src/next_ros2ws_core/src/docking_contracts.py`
- `src/next_ros2ws_core/src/docking_gate.py`
- `src/next_ros2ws_core/src/docking_motion_gate.py`
- `src/next_ros2ws_core/src/docking_insertion_controller.py`
- `src/next_ros2ws_core/src/docking_supervisor.py`
- `src/next_ros2ws_core/src/zone_manager.py`

#### 10.5.1 Full Detection-to-Dock Pipeline

The pipeline is triggered when a zone's `action_point_config` has `point_type='shelf'` AND `recognize=True`.

```mermaid
sequenceDiagram
    participant MM as MissionManager
    participant DB as SQLite DB
    participant SD as ShelfDetector node
    participant ZM as ZoneManager
    participant DS as DockingSupervisor
    participant NAV as Nav2

    MM->>DB: Load zone_meta + action_point_config
    MM->>DB: Read shelf template (family_key, dimensions)
    Note over MM: template dims: width_min/max, depth_min/max

    MM->>SD: /{shelf_detector_node}/set_parameters\n(expected_width_min/max ± 15% margin,\n expected_depth_min/max)
    MM->>SD: /shelf/set_enabled (SetBool, True)

    loop Poll /shelf/status_json (timeout 30s)
        SD-->>MM: JSON status_json
        alt valid candidate AND stability_hold >= 3s
            MM->>SD: /shelf/commit (Trigger)
            Note over SD: Locks pose as CommittedDockFrame
        else not found after timeout
            MM->>NAV: Angular nudge maneuver\n(shelf_detection_nudge_angular_speed_rad_s)
        end
    end

    MM->>ZM: Trigger docking with CommittedDockFrame
    ZM->>DS: Build docking plan from template dimensions
    Note over DS: Derive safety profile:\n carried_load_width_m\n carried_load_depth_m\n carried_load_padding_m\n exclusion_radius_m
    ZM->>NAV: Follow pre-entry Nav2 segments
    ZM->>DS: Acquire MotionAuthorityLease
    DS->>DS: FrozenInsertionController: straight insertion
    DS-->>ZM: SUCCESS or FAULT
```

#### 10.5.2 DockingSupervisor FSM

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> SEARCH : start docking
    IDLE --> FAULT : unexpected error

    SEARCH --> CANDIDATE_TRACKING : candidate found
    SEARCH --> ABORT_STOP : abort requested

    CANDIDATE_TRACKING --> SEARCH : candidate lost
    CANDIDATE_TRACKING --> QUALIFY : candidate stable
    CANDIDATE_TRACKING --> ABORT_STOP : abort requested

    QUALIFY --> SEARCH : qualification failed
    QUALIFY --> PRE_ALIGN_CENTERLINE : qualified
    QUALIFY --> ABORT_STOP : abort requested

    PRE_ALIGN_CENTERLINE --> HOLD_STABLE : aligned
    PRE_ALIGN_CENTERLINE --> CONTROLLED_RETREAT : misaligned
    PRE_ALIGN_CENTERLINE --> ABORT_STOP : abort requested

    HOLD_STABLE --> COMMIT_DOCK_FRAME : stable hold achieved
    HOLD_STABLE --> ABORT_STOP : abort requested

    COMMIT_DOCK_FRAME --> MOVE_TO_ENTRY : frame committed
    MOVE_TO_ENTRY --> INSERT : at entry point
    INSERT --> VERIFY_SEATED : depth reached
    VERIFY_SEATED --> SUCCESS : seated confirmed

    ABORT_STOP --> CONTROLLED_RETREAT : stopped
    CONTROLLED_RETREAT --> SEARCH : retry
    CONTROLLED_RETREAT --> IDLE : done
    CONTROLLED_RETREAT --> FAULT : retreat failed

    FAULT --> IDLE : recovery
```

The `_ALLOWED_TRANSITIONS` dictionary in `docking_supervisor.py` enforces these edges — any transition not in the map raises an error.

#### 10.5.3 Straight Insertion Controller

`docking_insertion_controller.py` implements a `FrozenInsertionController` that:

- Outputs **pure forward motion only** — zero lateral velocity is commanded.
- Uses jerk-limited acceleration ramp up to insert speed.
- Monitors force/depth feedback to detect seated state.
- Validates motion authority epoch on every command cycle to prevent stale commands from running after a lease has been revoked.
- Has an independent no-progress timeout watchdog.

#### 10.5.4 Motion Authority Leasing

Defined in `docking_contracts.py` as `MotionAuthorityLease`:

| Field | Purpose |
|-------|---------|
| `owner` | Which component holds authority (`MotionAuthorityOwner` enum) |
| `epoch` | Monotonically increasing integer — revoked when incremented |
| `state` | Current lease state |
| `expires_at_sec` | Wall-clock expiry (prevents indefinite holds) |

Any component that receives a command with a stale epoch silently discards it. This prevents orphan motion commands from a previous insertion attempt from executing if the supervisor restarts or aborts.

**Known bug (Bug 5):** If no shelf safety profile is available and a `lift_up` is executed, the mission manager falls through silently without warning the operator. See the Debugging manual.

---

### 10.6 PGV Localization Subsystem

Main files:
- `src/next_ros2ws_pgv/src/pgv_reader.py`
- `src/next_ros2ws_pgv/src/pgv_localizer.py`
- `src/next_ros2ws_pgv/config/tag_map.yaml`
- `src/next_ros2ws_pgv/config/pgv_localization.yaml`

#### 10.6.1 Localization Flow & Internal Algorithms

```mermaid
graph TD
    HW[P+F R3138 Reader] -->|RS-485| Reader[pgv_reader]
    Reader -->|/pgv/pose| Localizer[pgv_localizer]
    Reader -->|/pgv/tag| Localizer
    Map[tag_map.yaml] --> Localizer
    Localizer -->|/initialpose| AMCL[Nav2 AMCL]
    Localizer -->|/pgv/corrected_pose| UI[Web UI Visualization]
```

**Algorithm Details inside `pgv_localizer`:**
1. **Dead Reckoning Tracking:** The localizer subscribes to `/odom` to track how far the robot has moved since the last valid Matrix Tag was seen (`_dist_since_tag`). If `odom_flip_180` is enabled (for controllers that integrate inverted heading), the localizer applies a $R(\pi)$ rotation to the full pose to recover the physical-frame translation before tracking distance.
2. **Heading Calculation (Yaw):** By default, the robot's absolute heading is NOT derived from the tag's map orientation. Instead, `use_pgv_angle_for_yaw` (default: True) uses the raw relative angle between the PGV camera and the tag matrix.
   - Formula: `robot_yaw = pgv_angle - pgv_camera_mount_yaw_deg`.
   - If the computed heading is exactly 180° off, `pgv_camera_mount_yaw_deg` can be adjusted.
3. **Data Gating & Rejection:** Readings are actively rejected if:
   - Tag ID is `0` (the reader reports 0 when it sees only colored tape or bare floor).
   - Tag ID is not found in the loaded `tag_map.yaml`.
   - The message timestamp age exceeds `max_reader_age_s` (default: 0.5s), preventing stale data jumps.
4. **EMA Smoothing:** The localizer applies an Exponential Moving Average to rapid, successive readings of the same tag to suppress high-frequency jitter before publishing the corrected `PoseWithCovarianceStamped`.

#### 10.6.2 Sign Verification Procedure

The PGV reader's orientation relative to the robot base must be verified to ensure the signs of X, Y, and Yaw readings match the `base_link` frame.

```bash
ros2 run next_ros2ws_pgv pgv_sign_test
```

1. **Forward (+X)**: Jog robot forward. `pgv/pose.position.x` should increase.
2. **Left (+Y)**: Jog robot left. `pgv/pose.position.y` should increase.
3. **CCW (+Yaw)**: Rotate robot counter-clockwise. `pgv/angle_deg` should increase.

**Rule:** If you flip one axis sign, you **must** also flip `pose_yaw_sign` to keep the 2D rotation group consistent. A lone yaw flip without a matching axis flip will result in computed poses jumping to garbage coordinates.

#### 10.6.3 Camera Mounting (Mechanical)

| Property | Value |
|----------|-------|
| Mounting Location | Rear centered, 12 cm behind rear chassis edge |
| Vertical Offset | 10 cm above base_link plane (`z = 0.10`) |
| X Offset | -0.52 m from base_link |
| Orientation | Downward-facing, optical axis straight down |

The normal mounting source is the URDF/TF transform (`base_link` $\rightarrow$ `pgv_link`). However, if TF is unavailable, `pgv_localizer` provides fallback parameter mounts (`base_to_pgv_x`, `base_to_pgv_y`, `base_to_pgv_yaw_deg`).

---

## 11. Algorithms And Control Flows

### 11.1 Safety Controller — Layered Safety

Main code:

- `src/next_ros2ws_core/src/safety_controller.py`

#### 11.1.1 Safety Priority Stack

From highest to lowest priority (hardcoded in `SafetyController`):

| Priority | Condition | Notes |
|----------|-----------|-------|
| 1 (highest) | **E-STOP** | Manual override — never bypassed. NOT cleared by manual override flag. |
| 2 | **Localization confidence** | Zero-only stop: AMCL covariance proxy, configurable epsilon. |
| 3 | **Obstacle distance / TTC** | LiDAR time-to-collision model. |

Manual override disables obstacle detection AND localization gating. It does **not** disable E-STOP.

```mermaid
flowchart TD
    CMD[Incoming cmd_vel] --> ESTOP{E-STOP active?}
    ESTOP -->|Yes| ZERO1[Publish zero cmd_vel]
    ESTOP -->|No| OVERRIDE{Manual override?}

    OVERRIDE -->|Yes| PASSTHRU[Pass through to wheel controller]
    OVERRIDE -->|No| LOCCHECK{Localization\nconfidence ≤ epsilon?}

    LOCCHECK -->|Yes| ZERO2[Publish zero cmd_vel]
    LOCCHECK -->|No| OBSCHECK{Obstacle within\nhardstop zone\nOR TTC < stop_threshold?}

    OBSCHECK -->|Yes| DIRESCAP{Directional\nescape allowed?}
    DIRESCAP -->|Yes| ESCAPEPASS[Allow reverse escape\neven with front obstacle]
    DIRESCAP -->|No| ZERO3[Publish zero cmd_vel]
    OBSCHECK -->|No| TTCWARN{TTC < warn\nOR distance < warning?}

    TTCWARN -->|Yes| SLOWDOWN[Scale speed down\nmin=0.25, publish slowed cmd]
    TTCWARN -->|No| PASSTHRU2[Pass through to wheel controller]
```

#### 11.1.2 Obstacle Detection Pipeline

Input topics:
- `/scan` — front LiDAR
- `/scan2` — rear LiDAR
- `/scan_combined_cloud` — merged PointCloud2 from `scan_merger`

Processing steps:

1. **Body echo filter:** Exclude returns in the range `0.14m – 0.18m` (robot body self-reflection in recessed lidar pockets).
2. **Directional segmentation:** Front sector ±70° half-angle, rear sector ±70° half-angle.
3. **Median filtering:** 5-bin window over point distances.
4. **Distance zone classification:**

| Zone | Autonomous | Manual |
|------|-----------|--------|
| Critical (hard stop) | 0.22m | 0.05m |
| Hard stop threshold | 0.35m | 0.35m |
| Warning | 0.60m | 0.60m |
| Safe | 1.00m | 1.00m |

5. **TTC model:**
   - STOP if TTC < 0.9s
   - WARN if TTC < 1.6s
   - Slowdown scale min: 0.25, TTC buffer: 0.7s, distance buffer: 0.25m

6. **Confirm frames:** Obstacle must be present for `obstacle_stop_confirm_frames` (default 2) consecutive cycles to trigger stop. Clear requires `obstacle_clear_confirm_frames` (default 3) clean cycles.

Important thresholds (all configurable via ROS parameters):

| Parameter | Default |
|-----------|---------|
| `autonomous_critical_zone_m` | 0.22 |
| `manual_critical_zone_m` | 0.05 |
| `obstacle_hard_stop_distance_m` | 0.35 |
| `ttc_stop_sec` | 0.9 |
| `ttc_warn_sec` | 1.6 |
| `obstacle_forward_half_angle_deg` | 70 |
| `obstacle_rear_half_angle_deg` | 70 |
| `obstacle_min_points` | 4 |

QoS note: Sensor subscriptions use `BEST_EFFORT` (`_SENSOR_QOS`). LiDAR drivers publish with `BEST_EFFORT`. Using `RELIABLE` results in zero messages — the safety controller would be obstacle-blind.

#### 11.1.3 Localization Monitor

- Subscribes to `/amcl_pose` (`PoseWithCovarianceStamped`).
- Uses the diagonal x,y covariance elements as a confidence proxy.
- Applies exponential confidence scoring internally.
- Zero-only stop: only stops the robot when confidence is at or below `localization_zero_stop_epsilon` (default: 0.0 — effectively only on true zero confidence).
- Threshold params (`confidence_threshold`, `confidence_resume_threshold`) are retained for backward compatibility and diagnostics, but the primary gate is the epsilon check.

#### 11.1.4 Manual Override Scope

| Behavior | Manual Override Effect |
|----------|----------------------|
| Obstacle detection stop | **Disabled** |
| Localization confidence stop | **Disabled** |
| E-STOP | **Not affected — always active** |
| Directional reverse escape | Always enabled regardless of obstacle state |

---

### 11.2 Zone Arrival Validation

Main code: `zone_manager.py`

Arrival is validated using **footprint collision** rather than pure Euclidean point-in-circle:

| Parameter | Default | Purpose |
|-----------|---------|---------|
| `zone_arrival_footprint_polygon` | 0.40m front, 0.37m side box | Robot footprint projected at zone |
| `zone_arrival_footprint_padding` | 0.02m | Safety buffer added to footprint polygon |
| `zone_position_tolerance` | 0.10m | Secondary Euclidean distance check |

Validation flow:
1. Read robot pose from TF buffer (`base_link` frame relative to `map`).
2. Project robot footprint polygon at current pose.
3. Check if padded footprint intersects the zone boundary polygon.
4. Apply secondary `zone_position_tolerance` check (0.10m radius from zone center).
5. Both checks must pass for arrival to be confirmed.

This means a robot that stops geometrically close to a zone boundary but whose footprint does not intersect the zone will NOT be considered arrived. This prevents false arrivals from diagonal approaches.

---

### 11.3 Dual-LiDAR Scan Merge

Main code:

- `src/next_ros2ws_tools/src/scan_merger.py`

Algorithm:

1. Subscribe to front and rear scans with `BEST_EFFORT`.
2. Queue incoming scans and pair approximately by timestamp.
3. Transform both scans into one output frame.
4. Merge beams into a full union scan.
5. Optionally fill tiny angular gaps and beam-footprint gaps.
6. Publish both `LaserScan` and `PointCloud2`.

Important assumptions:

- Frame transforms exist, or fallback mount poses are correct.
- Partial fallback is allowed when one side is late.
- The merged output is a safety visualization/product, not a SLAM input by default.

**Known issue (Bug 6):** Division by `angle_increment` is performed internally. An `isfinite` check is present but there is no explicit guard against a zero increment value. A malformed scan message with `angle_increment = 0.0` that somehow passes the `isfinite` check would cause a divide-by-zero. In practice this does not occur with standard LiDAR drivers but should be validated when adding new sensor sources.

---

### 11.4 Correlative Relocalization

Main code:

- `src/next_ros2ws_tools/src/auto_reloc.py`

Algorithm:

1. Wait for map, scans, and optional keepout mask.
2. Convert scans into candidate point sets, optionally bundled over time.
3. Build a distance transform over occupied map cells.
4. Sample candidate poses in coarse, medium, and fine passes.
5. Score candidates using robust residuals.
6. Reject ambiguous or keepout-invalid candidates.
7. Optionally refine with a small particle pass.
8. Publish accepted pose to `/initialpose`.

Why it exists:

- To recover localization without relying purely on AMCL's existing estimate.

Risk:

- This node has many thresholds and can appear "successful" while still choosing a poor candidate if validation is made too lenient.

---

### 11.5 Path Following Semantics

Main code:

- `src/next_ros2ws_core/src/zone_manager.py`

The custom `FollowPath` action is semantic, not just geometric. It supports:

- named zones per waypoint
- shelf checks per waypoint
- bidirectional segment flags
- path-mode graph context
- loop and ping-pong behavior through `RosBridge` path metadata

`_execute_follow_path_segmented()` breaks a path into phases:

- move toward next waypoint
- optional orientation/alignment logic
- optional zone action
- optional shelf docking behavior

---

### 11.6 Shelf Handoff And Local Insertion

Main code:

- `zone_manager._execute_goal_pose_handoff_follow_path`
- `zone_manager._execute_shelf_straight_insertion`
- `docking_insertion_controller.py`
- `docking_gate.py`
- `docking_motion_gate.py`

Control flow:

1. Build a docking plan from target pose and shelf geometry.
2. Assess whether the robot is already staged or needs approach targets.
3. Follow Nav2 path phases to entry/approach points.
4. Freeze a committed dock frame.
5. Acquire motion authority lease for insertion.
6. Use `FrozenInsertionController` to advance straight in with bounded lateral and heading correction.
7. Stop at target depth and optionally verify final alignment.

Important safety/quality mechanisms:

- opening-width checks
- pre-entry qualification window
- motion epoch/lease validation
- pose-jump rejection
- no-progress timeout

---

## 12. UI And Backend Architecture

### 12.1 Structure

The web stack has three layers:

1. Flask routes in `zone_web_ui.py`
2. In-process ROS/business object `RosBridge`
3. Static templates/assets in `src/next_ros2ws_web/web/`

### 12.2 Route Design

`zone_web_ui.py` exposes:

- page routes like `/dev`, `/user`, `/editor`
- REST-like JSON endpoints under `/api/...`
- simple auth/session behavior for the dev panel
- camera snapshot access

Most route handlers are intentionally thin:

- parse HTTP payload
- check role/permission if needed
- call a method on `RosBridge`
- serialize the result

### 12.3 `RosBridge` Role

Despite its name, `RosBridge` is not just a ROS bridge. It is effectively the application service layer for:

- all ROS service and action clients used by the UI
- map PNG/live-map rendering
- path-mode graph handling
- robot-profile loading, validation, deployment, rollback
- recognition template storage and usage decoration
- runtime parameter editing for Nav2
- system-state aggregation and diagnostics

### 12.4 Browser-Side ROS

**Important architectural note:** The Flask web server uses **pure HTTP polling** — there are no WebSocket events pushed from Flask to the browser. The browser polls REST endpoints for state updates.

The repository also launches `rosbridge_websocket` (port 9090), and static assets include:

- `roslib.min.js`
- `ros2d.min.js`
- `eventemitter2.js`

So the UI is hybrid:

- most interactions use Flask HTTP endpoints backed by `RosBridge`
- the browser can additionally subscribe to ROS topics directly via the rosbridge WebSocket (port 9090) — this is a separate connection path from Flask

Do not confuse Flask HTTP polling with the rosbridge WebSocket subscription path. They are independent.

### 12.5 Auth And Permissions

`next_ops.py` defines roles:

- `viewer`
- `editor`
- `engineer`
- `admin`
- `service`

Permissions are checked at route level for newer settings/robot-model workflows.

Security notes (see Debugging manual §17 for full bug details):

- Passwords are hashed with SHA-256 without salt — vulnerable to rainbow table attacks.
- Default admin/admin credential is auto-created if no users exist.
- Session secret has a development fallback and should be overridden with `NEXT_WEB_UI_SESSION_SECRET` in production.

### 12.6 Desktop App

`desktop_app/` is a thin Electron shell:

- `main.js`: stores connection config, probes `/api/stack/health`, opens the robot-hosted UI, persists desktop-only settings (`autoConnect`, `maximizeOnStartup`, proxy mode) in `connection.json`.
- `preload.js`: exposes safe IPC methods, including desktop settings reads/writes.
- `renderer/connect.js`: connect form logic.

It does not replace the backend. It points a desktop window at the web app.

---

## 13. Hardware And Sensor Integration

### 13.1 Robot Description

Main files:

- `src/ui_ws/urdf/robot.urdf.xacro`
- `src/ui_ws/urdf/robot_core.xacro`
- `src/ui_ws/urdf/lidar.xacro`
- `src/ui_ws/urdf/ros2_control.xacro`
- `src/ui_ws/urdf/gazebo_control.xacro`

Key geometry from tracked defaults:

- chassis length: `0.80`
- chassis width: `0.58`
- wheel separation: `0.525`
- front laser at `x=0.35`
- rear laser at `x=-0.35`

### 13.2 Real Hardware vs Simulation

The main URDF switches by `sim_mode`:

- `sim_mode=true`: include Gazebo diff-drive plugin
- `sim_mode=false`: include custom ros2_control system plugin `next_motor_interface/KincoHardwareInterface`

Note: The repository does not include the `next_motor_interface` package. Real hardware builds rely on an external workspace or installed package.

### 13.3 Sensors

Tracked/default sensors:

- front LiDAR on `/scan`
- rear LiDAR on `/scan2`
- IMU frame `imu_link`
- optional camera launch via `v4l2_camera`

Potential mismatch:

- `robot1.yaml` references `camera_link`, but the default tracked URDF does not include a camera xacro.

### 13.4 Lift Integration

Lift-related defaults:

- command topic: `/lift/cmd_rpm`
- status topic: `/lift/status`

Lift actions are configured through `action_registry.py` and UI mappings.

---

## 14. Safety System

### 14.1 Safety Layers

The safety system is layered:

1. Operator E-stop.
2. Obstacle gate and TTC stop.
3. Localization invalid state.
4. Dynamic Nav2 keepout/speed filter bridge.
5. Manual override.

### 14.2 Costmap Filter Bridge

`keepout_zone_publisher` bridges safety state into Nav2 filter masks:

- `/safety/nav2_keepout_active`
- `/safety/nav2_keepout_direction`
- `/safety/nav2_speed_limit_percent`

These are converted into:

- `/keepout_filter_mask`
- `/speed_filter_mask`
- `/costmap_filter_info`
- `/speed_filter_info`

### 14.3 Safety Gating Flow

```mermaid
flowchart LR
    CMD[cmd_vel sources] --> MUX[twist_mux]
    MUX --> SAFE[safety_controller]
    LIDAR["scan_combined_cloud / scan / scan2"] --> SAFE
    AMCL["/amcl_pose"] --> SAFE
    SAFE --> ZERO[zero cmd]
    SAFE --> PASS[pass through]
    SAFE --> FILTER[dynamic keepout/speed state]
    FILTER --> KZP[keepout_zone_publisher]
    PASS --> WHEEL["/wheel_controller/cmd_vel_unstamped"]
    ZERO --> WHEEL
```

### 14.4 Where Safety Overrides Happen

- Final wheel command override: `safety_controller`
- Nav2 keepout/speed overlays: `keepout_zone_publisher`
- UI/manual override API: `RosBridge` + `zone_web_ui`
- Mission interruption on E-stop: `mission_manager`
- Path interruption on obstacle hold: `zone_manager`

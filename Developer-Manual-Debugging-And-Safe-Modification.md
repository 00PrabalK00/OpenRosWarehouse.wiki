# Developer Manual: Debugging And Safe Modification

Part of the [Developers Guide](Developers-Guide).

## 17. Debugging Manual

### 17.1 How To Debug Safely — Impact Analysis First

Before modifying any function, class, or method in this codebase:

1. Run `gitnexus_impact({target: "FunctionName", direction: "upstream"})` and review the blast radius (direct callers `d=1`, indirect dependents `d=2`, transitive `d=3`).
2. If the result is `HIGH` or `CRITICAL` risk — **stop and warn the user before proceeding**.
3. For unfamiliar code paths, use `gitnexus_query({query: "concept"})` to find execution flows rather than grepping.
4. For 360-degree view of one symbol (callers, callees, process participation), use `gitnexus_context({name: "symbolName"})`.

Impact depth meaning:

| Depth | Meaning | Required action |
|-------|---------|----------------|
| d=1 | WILL BREAK — direct callers/importers | Must update these |
| d=2 | LIKELY AFFECTED — indirect deps | Should test |
| d=3 | MAY NEED TESTING — transitive | Test if critical path |

Before committing, run `gitnexus_detect_changes()` to verify your changes only affect expected symbols and execution flows.

---

### 17.4 Common Build Errors

Symptom: `next_motor_interface/KincoHardwareInterface` plugin missing.

- Likely cause: external hardware plugin workspace not sourced or not installed.
- Files to inspect: `src/ui_ws/urdf/ros2_control.xacro`
- Fix strategy: source the external workspace or install the plugin package.

Symptom: duplicate package discovery or odd colcon behavior.

- Likely cause: nested mirror drift or missing `COLCON_IGNORE`.
- Files to inspect:
  - `src/ui_ws/src/COLCON_IGNORE`
  - `src/ui_ws/scripts/sync_workspace_mirror.py`
- Commands:
```bash
python3 src/ui_ws/scripts/sync_workspace_mirror.py --sync --check --colcon-ignore-mode top-level
```

---

### 17.5 Common Launch Errors

Symptom: `twist_mux` launch fails immediately.

- Likely cause: package not installed.
- Files: `src/ui_ws/launch/zone_nav_ui.launch.py`
- Command:
```bash
ros2 pkg prefix twist_mux
```

Symptom: simulation launch cannot find world file.

- Likely cause: custom `world:=...` argument points at a missing file.
- Files: `src/ui_ws/launch/launch_sim.launch.py`
- Fix strategy: verify the launch argument, or fall back to `src/ui_ws/worlds/small_warehouse.world`.

---

### 17.6 Common Runtime Errors

Symptom: robot never moves in autonomous mode.

- Likely causes:
  - `twist_mux` lock policy wrong
  - `safety_controller` blocking (E-STOP or localization confidence)
  - Nav2 not actually active
- Files:
  - `src/ui_ws/config/twist_mux.yaml`
  - `src/next_ros2ws_core/src/mode_switcher.py`
  - `src/next_ros2ws_core/src/safety_controller.py`
  - `src/next_ros2ws_core/src/stack_manager.py`
- Commands:
```bash
ros2 topic echo /control_mode
ros2 topic echo /cmd_vel_mux_out
ros2 topic echo /safety/obstacle_stop_active
ros2 service call /stack/status std_srvs/srv/Trigger "{}"
```

Symptom: Nav2 "Failed to make progress".

- Likely causes:
  - command source locked incorrectly
  - path corridor too strict
  - controller/path parameters too aggressive
- Files:
  - `src/next_ros2ws_core/src/zone_manager.py`
  - `src/ui_ws/config/nav2_params.yaml`
  - `src/ui_ws/config/twist_mux.yaml`

Symptom: safety node sees no scans.

- Likely cause: QoS mismatch — sensor subscriptions MUST use `BEST_EFFORT`.
- Files:
  - `src/next_ros2ws_core/src/safety_controller.py`
  - `src/next_ros2ws_tools/src/scan_merger.py`
- Expected: `_SENSOR_QOS` profile (defined at top of `safety_controller.py`) uses `ReliabilityPolicy.BEST_EFFORT`.

Symptom: mission stuck in INTERRUPTED and ResumeMission has no effect.

- Likely causes:
  - `interrupted_by` was set to a non-resumable reason (check via `/mission/status`)
  - `_mission_token` incremented by a concurrent `ClearMissionState` call
  - E-STOP is still active
- Diagnosis:
```bash
ros2 service call /mission/status next_ros2ws_interfaces/srv/GetMissionStatus "{}"
ros2 topic echo /safety/estop_active
```

Symptom: shelf docking aborts before insertion.

- Likely causes:
  - shelf candidate unstable (hold time < 3s)
  - opening width insufficient for template dimensions
  - pre-entry qualification window too tight
- Files:
  - `src/next_ros2ws_core/src/zone_manager.py`
  - `src/next2_shelf_simple/next2_shelf_simple/shelf_detector.py`
  - `src/next2_shelf_simple/next2_shelf_simple/shelf_geometric_refiner.py`
- Diagnosis: check `/shelf/status_json` topic output for `candidate_stability_hold_sec` value.

Symptom: shelf detector never finds candidate (30s timeout, then nudge loop).

- Likely causes:
  - Robot not in front of shelf
  - Template dimensions (width_min/max) too tight — detector reports no valid candidate even when shelf is present
  - Shelf detector not enabled (check `/shelf/set_enabled` service state)
- Fix: widen the template dimensions ±15% margin is applied by mission_manager but the underlying template may be misconfigured.

Symptom: relocalization says success but robot pose is wrong.

- Likely causes:
  - ambiguous warehouse geometry
  - keepout mask unavailable or too lenient
  - validation thresholds too permissive
- Files:
  - `src/next_ros2ws_tools/src/auto_reloc.py`
  - `src/next_ros2ws_tools/config/relocalization_params.yaml`

---

### 17.7 Common PGV Localization Errors

Symptom: Computed PGV poses jump to garbage coordinates (off the map).

- Likely causes:
  - You flipped an axis sign (`pose_x_sign` or `pose_y_sign`) without flipping `pose_yaw_sign`. In a 2D rotation group, flipping one translational axis requires flipping the rotational sign to maintain consistency.
  - The URDF `base_link` to `pgv_link` transform does not match physical reality.
- Files:
  - `src/next_ros2ws_pgv/config/pgv_localization.yaml`

Symptom: Robot heading is exactly 180° inverted when localized by PGV.

- Likely causes:
  - The parameter `pgv_camera_mount_yaw_deg` is incorrect. The `pgv_localizer` node calculates heading as `robot_yaw = pgv_angle - pgv_camera_mount_yaw_deg` by default.
  - Check if `odom_flip_180` is mistakenly enabled/disabled for your hardware base.
- Fix: Change `pgv_camera_mount_yaw_deg` from `0.0` to `180.0` (or vice versa) in `pgv_localization.yaml`.

Symptom: PGV ignores tags even when passing directly over them.

- Likely causes:
  - The reader timestamp is stale (`age > max_reader_age_s`). Check the system clock and RS-485 latency.
  - The tag ID is missing from `tag_map.yaml`. (Tag 0 is intentionally ignored as it represents floor/tape).
- Commands:
```bash
ros2 topic echo /pgv/tag
ros2 topic echo /diagnostics
```

---

### 17.8 Common TF Issues

Symptom: pose lookups fail between `map` and base frame.

- Likely causes:
  - wrong base frame (`base_link` vs `base_footprint`)
  - missing RSP or AMCL
  - bad clock / stale transforms
- Commands:
```bash
ros2 run tf2_ros tf2_echo map base_footprint
ros2 run tf2_ros tf2_echo odom base_link
ros2 run tf2_tools view_frames
```

---

### 17.8 Common UI/Backend Issues

Symptom: API route works but UI display is stale.

- Likely causes:
  - `RosBridge` cache not refreshed
  - front-end polling route mismatch
  - topic override mismatch in UI mappings
- Files:
  - `src/next_ros2ws_web/src/zone_web_ui.py`
  - `src/next_ros2ws_web/src/ros_bridge.py`
  - `src/next_ros2ws_core/src/settings_manager.py`

Symptom: dev page locked unexpectedly.

- Cause: password gate configuration plus session flag handling.
- Files:
  - `src/next_ros2ws_web/src/zone_web_ui.py`
  - `src/next_ros2ws_web/web/static/resources/operator_access.yaml`
- Also inspect:
  - local untracked `operator_access.local.yaml`
  - env vars `NEXT_DEV_UI_PASSWORD` and `NEXT_OPERATOR_ACCESS_FILE`

---

### 17.9 Testing Without Hardware — Simulation Environment

The simulation entry point is `src/ui_ws/launch/launch_sim.launch.py`.

```bash
# Launch full simulation (Gazebo + Nav2 + UI stack)
ros2 launch ui_ws launch_sim.launch.py use_sim_time:=true

# Or with a custom world
ros2 launch ui_ws launch_sim.launch.py use_sim_time:=true world:=/path/to/world.world
```

Key simulation flags:

| Parameter | Value for sim | Effect |
|-----------|--------------|--------|
| `use_sim_time` | `true` | All nodes use `/clock` from Gazebo |
| `sim_mode` | `true` (auto-set by `launch_sim.launch.py`) | URDF selects Gazebo diff-drive plugin instead of `KincoHardwareInterface` |

Default world file: `src/ui_ws/worlds/small_warehouse.world`

**Note on `sim_mode` vs `use_sim_time`:**
- `use_sim_time=true` affects ROS clock only.
- `sim_mode=true` selects the Gazebo control plugin in the URDF via `rsp.launch.py`. Both must be set for a complete simulation.

When testing safety controller behavior in simulation:
- `/scan` and `/scan2` are published by Gazebo's LiDAR plugins.
- The QoS on simulated scans may differ from real hardware — if the safety controller appears obstacle-blind, check that the Gazebo plugin is publishing with `BEST_EFFORT` or that the safety controller's sensor subscriptions are using a compatible QoS.

---

### 17.10 Log Locations

Stack process logs are written by `stack_manager.py`:

```
{repo_dir}/log/stack_manager/
    nav_{stack_name}_{timestamp}.log    ← navigation stack stdout/stderr
    slam_{stack_name}_{timestamp}.log   ← SLAM stack stdout/stderr
    owner.lock                          ← stack ownership lock file
```

`repo_dir` is resolved by `stack_manager._resolve_ui_root()` — typically the workspace root where the `src/ui_ws` tree is located. The resolved path is logged at startup:
```
INFO: repo_dir: /home/next/testBuild
INFO: stack logs: /home/next/testBuild/log/stack_manager
```

To find the latest logs:
```bash
ls -lt ~/testBuild/log/stack_manager/ | head -10
```

ROS 2 node logs (separate from stack process logs):
```bash
~/.ros/log/
```

SQLite database:
```bash
~/DB/robot_data.db
```

Event log (JSONL, grows indefinitely — see maintenance notes):
- Location defined in `next_ops.py` event log path constant. Check the source for the exact path if it has been customized via environment variable.

---

### 17.11 Database Inspection

The runtime database is at `~/DB/robot_data.db`.

```bash
# View schema
sqlite3 ~/DB/robot_data.db .schema

# List all zones
sqlite3 ~/DB/robot_data.db "SELECT id, name, x, y FROM zones;"

# List all paths
sqlite3 ~/DB/robot_data.db "SELECT id, name FROM paths;"

# Inspect current mission state
sqlite3 ~/DB/robot_data.db "SELECT * FROM mission_state;"

# List map layers
sqlite3 ~/DB/robot_data.db "SELECT id, name, type FROM map_layers;"

# Inspect UI mappings (topic overrides)
sqlite3 ~/DB/robot_data.db "SELECT * FROM ui_mappings;"

# Count events in event log table (if stored in DB rather than JSONL)
sqlite3 ~/DB/robot_data.db "SELECT COUNT(*) FROM events;"
```

Useful when debugging mission stuck states:
```bash
sqlite3 ~/DB/robot_data.db "SELECT running, pending_resume, interrupted_by, progress, mission_type FROM mission_state;"
```

To reset a stuck mission state manually (use only as last resort — prefer the `/mission/clear` service):
```bash
sqlite3 ~/DB/robot_data.db "UPDATE mission_state SET running=0, pending_resume=0, interrupted_by='' WHERE id=1;"
```

---

## 18. How To Safely Modify The Codebase

### 18.1 Which Nodes Are Hot-Restartable vs Require Full Relaunch

Not all nodes can be safely restarted in isolation. The following classification is based on state ownership and ROS graph coupling:

**Hot-restartable (restart without full stack relaunch):**

| Node | Why safe to restart |
|------|-------------------|
| `safety_controller` | Stateless between commands — subscribes and gates. No persistent state. |
| `keepout_zone_publisher` | Purely reactive — rebuilds state from subscriptions. |
| `scan_merger` | Stateless scan aggregation — reconnects on restart. |
| `auto_reloc` | One-shot relocalization — restarting just reruns it. |
| `map_dotted_truth_worker` | Subprocess, not a ROS node — spawned per-request. |
| Flask web UI (`zone_web_ui`) | Reconnects to `RosBridge` on restart. Session state lost. |

**Requires full stack relaunch or careful sequencing:**

| Node | Why restart is risky |
|------|---------------------|
| `mission_manager` | Owns mission state. On restart, transitions RUNNING→PAUSED. Must call ResumeMission after restart. |
| `zone_manager` | Active Nav2 goal is abandoned on restart. Must clear and reissue. |
| `navigation_arbitrator` | Active goal handle is lost. Nav2 may be left executing an orphan goal. Cancel via Nav2 directly before restarting. |
| `stack_manager` | Manages subprocess lifecycle. Restarting kills nav/slam subprocesses. Full relaunch needed. |
| `map_manager` | Holds active map state. Restarting requires re-selecting the map. |
| `docking_supervisor` | Active insertion will be abandoned. Motion authority lease expires. Robot stops safely. |

**General rule:** Any node that holds action client goal handles or motion authority leases should be considered non-hot-restartable. Always call the appropriate cancel/clear service before restarting these nodes.

---

### 18.2 Add A New ROS 2 Node

Inspect and edit:

- package `setup.py` or `CMakeLists.txt`
- package `package.xml`
- new source file under the correct package `src/...`
- launch file under `src/ui_ws/launch/`
- config section in `src/ui_ws/config/robot.yaml` if the node is configurable

Also:

- decide whether the node belongs in the management plane or should be stack-scoped
- add tests if the node contains control logic

### 18.3 Add A New Package

Inspect:

- `src/`
- `src/ui_ws/scripts/sync_workspace_mirror.py`
- `src/ui_ws/package.xml` if bringup depends on the package

Then:

- add `package.xml`
- update mirror tooling if needed
- add launch integration only after deciding ownership and startup mode

### 18.4 Add A New Topic

Inspect:

- `src/next_ros2ws_core/src/topic_catalog.py`
- `src/next_ros2ws_web/src/ros_bridge.py`
- `src/next_ros2ws_core/src/settings_manager.py`

If the topic is UI-configurable:

- add a default to `topic_catalog.py`
- add route/UI exposure if needed
- ensure DB-backed UI mappings can override it cleanly

### 18.5 Add A New Service

Inspect:

- `src/next_ros2ws_interfaces/srv/`
- `src/next_ros2ws_interfaces/CMakeLists.txt`
- provider node in `next_ros2ws_core` or `next_ros2ws_tools`
- `RosBridge` and `zone_web_ui` if the web API should expose it

### 18.6 Add A New Parameter

Inspect:

- node source file
- `src/ui_ws/config/robot.yaml` or `nav2_params.yaml`
- relevant route/editor APIs if the parameter should be editable at runtime

Guidance:

- prefer `robot.yaml` for custom Python nodes
- prefer `nav2_params.yaml` for Nav2-owned parameters

### 18.7 Add A Launch Argument

Inspect:

- `src/ui_ws/launch/zone_nav_ui.launch.py`
- `src/next_ros2ws_core/src/stack_manager.py` if the argument affects stack mode

Keep launch arguments consistent across:

- main launch
- simulation launch
- direct navigation/slam launches when applicable

### 18.8 Add A UI Feature

Inspect:

- `src/next_ros2ws_web/src/zone_web_ui.py`
- `src/next_ros2ws_web/src/ros_bridge.py`
- related template in `src/next_ros2ws_web/web/templates/`
- related static JS/CSS under `src/next_ros2ws_web/web/static/`

Guidance:

- keep route handlers thin
- put ROS/domain logic in `RosBridge`
- put reusable policy/validation in `next_ops.py` if it is not ROS-specific

### 18.9 Add A Backend Endpoint

Inspect:

- `zone_web_ui.py` for route
- `RosBridge` for implementation
- `next_ops.py` for permission or validation helpers

### 18.10 Add A New Robot Config Option

Inspect:

- `src/next_ros2ws_web/src/ros_bridge.py`
- `src/next_ros2ws_web/src/next_ops.py`
- `src/ui_ws/config/robot_profiles/*.yaml`
- `src/ui_ws/config/robot_runtime_config/`

### 18.11 Add A New Navigation Behavior

Choose the right layer first:

- Nav2 controller behavior change: `next_nav2_controller`
- semantic zone/path sequencing change: `zone_manager`
- public request arbitration change: `navigation_arbitrator`
- mission-level sequencing change: `mission_manager`

### 18.12 Add A New Sensor

Inspect:

- `src/ui_ws/urdf/*.xacro`
- `src/ui_ws/config/robot_profiles/*.yaml`
- `scan_merger`, `RosBridge`, or safety code if the sensor changes runtime perception

### 18.13 Add A New Safety Rule

Inspect:

- `src/next_ros2ws_core/src/safety_controller.py`
- `src/next_ros2ws_core/src/keepout_zone_publisher.py`
- `src/ui_ws/config/robot.yaml`

Be careful:

- command gating is safety-critical
- keepout bridge semantics must stay consistent with costmap filters

### 18.14 Add A New Test

Good targets:

- pure logic in `next_ros2ws_core` helper modules
- `RosBridge` storage and normalization routines
- route-level behavior in `zone_web_ui.py`

Best missing targets (no tests currently exist for these):

- `zone_manager`
- `safety_controller`
- `scan_merger`
- `auto_reloc`

### 18.15 Update Documentation After Changes

Update:

- this manual
- `wiki/Home.md` if the operational entry points change
- `src/ui_ws/README.md` only after confirming it still reflects the live architecture

---

## 19. QA & Manual Testing Checklist

This checklist tracks the functional verification of the robot stack, including manual controls, autonomy, and configuration subsystems.

### 19.1 Basic Hardware & Control
- **Relocation:**
  - [x] Manual Reloc
  - [x] Auto Reloc
- **Manual Move:**
  - [x] Joystick
  - [x] Mode Change (Stack Mode)
- **Lift:**
  - [x] UP and DOWN
  - [x] Status Word Verification
- **Battery:**
  - [x] Verify battery percentage and detail telemetry updates

### 19.2 Navigation & Pathing
- **Nav Controls:**
  - [x] Start Nav
  - [ ] Cancel Nav
  - [ ] Pause Nav
- **Home Page / Sidebar:**
  - [x] Free Nav
  - [x] Path Mode (Standard & Saved)
- **Objects & Layouts:**
  - [x] Path & POI management
  - [x] Clear/Save/Delete Layouts
  - [x] Map Switching / Persistence
- **Autonomy Quality:**
  - [x] Path Following (Repeatable?)
  - [ ] Path Following (Smoothness, Lateral/Spin Error)
  - [x] Zone Following & Constraint Respect (Shortest path, directionality)
  - [x] POI Property Execution

### 19.3 Map Editing & Rules
- **2D Map Tools:**
  - [x] Draw/Erase on Map (Brush sizing)
  - [x] Dotted Map vs. Truth Map visualization
  - [x] Map Stitching
- **Zones & POIs:**
  - [x] Point Adding (Normal, Action, Charge)
  - [x] Point manipulation (Move/Rotate Heading)
  - [x] Persistence across restarts
- **Map Rules:**
  - [x] No Entry, Caution, and Speed filters
  - [x] Shape addition and persistence

### 19.4 Recognition & Shelf Workflow
- **Library Management:**
  - [ ] Template CRUD (Create, Save, Delete)
  - [ ] Geometry Drawing (Capture Rects, Anchor Points)
  - [ ] Dimension Persistence (Width/Depth)
  - [ ] Validation Logic (Blocks invalid saves)
- **Docking Performance:**
  - [x] Docking into Shelfs
  - [x] Collision-free entry/exit (Stress test: 20+ cycles)
  - [ ] Insertion Alignment (Lateral centering)
- **Workflow Integration:**
  - [x] Trigger on Shelf Action Point
  - [x] Pre-Point Navigation
  - [x] Shelf Detector Parameter Sync (Width/Depth push)
  - [x] Fallback to Nearest Path on "SHELF_NOT_DETECTED"

### 19.5 Device Config & System
- **Component Relaunching:**
  - [ ] LiDAR Front/Rear individual restart
  - [ ] IMU / Localization restart
  - [ ] Shelf Detector enable/disable service
- **Process Management:**
  - [ ] PID Tracking / Watchdog verification
  - [ ] Zombie process cleanup
- **Hardware Interface:**
  - [ ] Kinco Motor independent enable/disable
  - [ ] CAN Health reflection (can0)
- **Settings:**
  - [x] Basic (Startup, Translation, Screen Gestures)
  - [x] Appearance (Skins, Languages, UI Styles)
  - [x] Hardware Tests working

### 19.6 Diagnostics & Logs
- **Diagnostics:**
  - [x] Popup shows active diagnostics
  - [x] Auto-update on new diagnostic arrival
- **Logs:**
  - [x] Issue tracking and event history
  - [ ] Error clearing through logs
  - [ ] Severity filtering and persistence

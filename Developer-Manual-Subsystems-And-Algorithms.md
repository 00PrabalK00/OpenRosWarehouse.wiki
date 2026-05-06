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

Flow:

1. Public requests enter through `navigation_arbitrator`.
2. `zone_manager` translates semantic zone/path requests into Nav2 goals.
3. Nav2 `planner_server` and `controller_server` execute.
4. `NextNav2Controller` computes `cmd_vel`.
5. `twist_mux` and `safety_controller` handle command arbitration and gating.

Developer note:

- `zone_manager` is not a thin wrapper over Nav2. It adds path segmentation, per-waypoint actions, shelf checks, pre-alignment, insertion takeover, and retry behavior.

### 10.2 Mission Subsystem

Main files:

- `src/next_ros2ws_core/src/mission_manager.py`
- `src/next_ros2ws_core/src/action_registry.py`
- `src/next_ros2ws_core/src/db_manager.py`

Mission behavior:

- Stores running state in DB.
- Dispatches one zone at a time via public `GoToZone`.
- Can pause or be interrupted by E-stop.
- Supports lift and shelf-related post-arrival actions via configured mappings and status topics.

### 10.3 Map And Editor Subsystem

Main files:

- `src/next_ros2ws_core/src/map_manager.py`
- `src/next_ros2ws_core/src/map_layer_manager.py`
- `src/next_ros2ws_core/src/map_editor_manager.py`
- `src/next_ros2ws_core/src/map_dotted_truth.py`
- `src/next_ros2ws_web/src/dotted_map.py`

Division of responsibility:

- `map_manager`: upload/import/select active map.
- `map_layer_manager`: DB-backed filter object storage.
- `map_editor_manager`: staging and export of edited maps.
- `map_dotted_truth.py`: keeps dotted/source map metadata coherent.
- `next_ros2ws_web/dotted_map.py`: heavy dotted-render algorithm for UI presentation.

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

This subsystem is powerful but concentrated inside `RosBridge`, which is a maintainability risk.

### 10.5 Shelf Docking Subsystem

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

Flow:

1. Shelf detector finds reflector hotspots.
2. Geometric refiner validates and refines the pose.
3. `zone_manager` builds a shelf docking plan.
4. `zone_manager` follows pre-entry Nav2 segments.
5. When aligned, `zone_manager` takes motion authority and runs local insertion using `FrozenInsertionController`.

## 11. Algorithms And Control Flows

### 11.1 Safety Gating

Main code:

- `src/next_ros2ws_core/src/safety_controller.py`

Algorithm summary:

1. Read incoming command and determine intended direction (stopped, forward, reverse, turning).
2. Read localization confidence from AMCL covariance proxy.
3. Prefer union point cloud from `scan_merger`; if stale, fall back to raw scans.
4. **Advanced Scan Filtering**: When using raw scans (e.g., in recessed body pockets), filters out self-echoes using `raw_scan_self_echo_range_m` and `raw_scan_opening_half_angle_deg`.
5. Transform points into robot base frame.
6. Ignore likely body echoes using footprint/body heuristics.
7. **Sector-Based Classification**: Classifies obstacles into 8 sectors (N, NE, E, SE, S, SW, W, NW).
8. **Motion Component Blocking**: Determines which specific motion components (forward, reverse, left_turn, right_turn) are blocked based on sector occupancy.
9. **Debug Visualization**: Publishes `MarkerArray` to `/safety/debug_markers` for real-time visualization of safety zones and classification reasons in RVIZ.
10. Determine blocked direction and optional speed scale.
11. Publish either zeroed command, slowed command, or pass-through command.
12. Publish state topics for UI and costmap-filter bridge.

Important thresholds:

- `obstacle_hard_stop_distance_m`
- `obstacle_emergency_stop_distance_m`
- `ttc_stop_sec`
- `ttc_warn_sec`
- `obstacle_forward_half_angle_deg`
- `obstacle_rear_half_angle_deg`
- `raw_scan_self_echo_range_m`
- `raw_scan_opening_half_angle_deg`
- `obstacle_min_points`

Edge cases:

- QoS mismatch causes silent blindness.
- Wrong base frame can misclassify front/rear obstacles.
- Manual override bypasses obstacle/localization gating except hard E-stop.
- Self-echoes in recessed lidar pockets can cause phantom stops if filtering is not tuned.

### 11.2 Dual-LiDAR Scan Merge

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

- Frame transforms exist or fallback mount poses are correct.
- Partial fallback is allowed when one side is late.
- The merged output is a safety visualization/product, not a SLAM input by default.

### 11.3 Correlative Relocalization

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

- To recover localization without relying purely on AMCL’s existing estimate.

Risk:

- This node has many thresholds and can appear “successful” while still choosing a poor candidate if validation is made too lenient.

### 11.4 Path Following Semantics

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

### 11.5 Shelf Handoff And Local Insertion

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

### 11.6 Dotted Map Rendering

Main files:

- `src/next_ros2ws_web/src/dotted_map.py`
- `src/map_editor/src/dotted_map.py`

There are two dotted-map implementations:

- `next_ros2ws_web/src/dotted_map.py`: sophisticated version for UI rendering, with component scoring, Hough-based wall segment extraction, clustering, snapping, deduplication, bridging, and multiple presets.
- `map_editor/src/dotted_map.py`: simpler legacy/standalone version.

This duplication is a technical-debt item.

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

The repository still launches `rosbridge_websocket`, and static assets include:

- `roslib.min.js`
- `ros2d.min.js`
- `eventemitter2.js`

So the UI is hybrid:

- some interactions use Flask endpoints backed by `RosBridge`
- some browser features can still use websocket ROS access directly

### 12.5 Auth And Permissions

`next_ops.py` defines roles:

- `viewer`
- `editor`
- `engineer`
- `admin`
- `service`

Permissions are checked at route level for newer settings/robot-model workflows.

Security notes:

- the dev-panel password is plaintext in YAML
- default session secret has a development fallback and should be overridden with `NEXT_WEB_UI_SESSION_SECRET`
- default login fallback creates `admin/admin` in the DB if no users exist

### 12.6 Desktop App

`desktop_app/` is a thin Electron shell:

- `main.js`: stores connection config, probes `/api/stack/health`, opens the robot-hosted UI, and now persists desktop-only Settings toggles such as `autoConnect`, `maximizeOnStartup`, and proxy mode in the same `connection.json`
- `preload.js`: exposes safe IPC methods, including desktop settings reads/writes used by the Settings tab
- `renderer/connect.js`: connect form logic

It does not replace the backend. It just points a desktop window at the web app.

Developer notes:

- The Settings tab now splits responsibility:
  - browser-safe preferences stay in `localStorage` inside `index.html`
  - desktop wrapper preferences are bridged through Electron IPC in `desktop_app/preload.js`
  - firmware update is a backend hook in `zone_web_ui.py` and only works when `NEXT_FIRMWARE_UPDATE_COMMAND` is defined on the host
- The File Management card no longer contains export/import stubs. It now exports a JSON bundle containing UI preferences, shortcut bindings, topic mappings, and desktop-shell settings when available.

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

Unclear or needs verification:

- The repository does not include the `next_motor_interface` package.
- Real hardware builds therefore rely on an external workspace or installed package.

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

Lift actions are currently configured through `action_registry.py` and UI mappings.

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
    LIDAR[scan_combined_cloud / scan / scan2] --> SAFE
    AMCL[/amcl_pose] --> SAFE
    SAFE --> ZERO[zero cmd]
    SAFE --> PASS[pass through]
    SAFE --> FILTER[dynamic keepout/speed state]
    FILTER --> KZP[keepout_zone_publisher]
    PASS --> WHEEL[/wheel_controller/cmd_vel_unstamped]
    ZERO --> WHEEL
```

### 14.4 Where Safety Overrides Happen

- Final wheel command override: `safety_controller`
- Nav2 keepout/speed overlays: `keepout_zone_publisher`
- UI/manual override API: `RosBridge` + `zone_web_ui`
- Mission interruption on E-stop: `mission_manager`
- Path interruption on obstacle hold: `zone_manager`

# Developer Manual: ROS 2 Nodes And Interfaces

Part of the [Developers Guide](Developers-Guide).

## 8. ROS 2 Nodes Reference

### 8.1 Core Nodes

#### `control_mode_manager`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/control_mode_manager.py`
- Purpose: Owns canonical `/control_mode` and `/set_control_mode`
- Publishes: `/control_mode`
- Subscribes: `/control_mode`
- Services: `/set_control_mode`
- Parameters: none beyond built-ins
- Notes: uses transient-local QoS so late-joining consumers get the current mode

#### `mode_switcher`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/mode_switcher.py`
- Purpose: Converts control mode into `twist_mux` locks
- Publishes:
  - `/twist_mux/locks/navigation`
  - `/twist_mux/locks/tracker`
  - `/twist_mux/locks/joystick`
- Subscribes: `/control_mode`
- Notes: safe default is `zones`; wrong lock policy here can block Nav2 and cause “Failed to make progress”

#### `navigation_arbitrator`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/navigation_arbitrator.py`
- Purpose: Serializes public navigation requests and forwards them to `zone_manager`
- Public actions:
  - `/go_to_zone`
  - `/zone_follow_path`
- Private action clients:
  - `/zone_manager/go_to_zone`
  - `/zone_manager/zone_follow_path`
- Services:
  - `/arbitrator/request_goal`
  - `/arbitrator/cancel_goal`
- Important internal state:
  - `_reserved_request`
  - `_active_request`
  - token-based request ownership
- Failure modes:
  - request rejected as busy
  - downstream action unavailable
  - cancellation races if both public and private handles are touched

#### `zone_manager`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/zone_manager.py`
- Purpose: Central semantic runtime for zones, paths, layouts, waypoint navigation, shelf handoff, and docking
- Data dependencies:
  - `DatabaseManager`
  - topic overrides from UI mappings
  - action mappings
  - shelf detection/refinement
- Public services:
  - `/save_zone`, `/delete_zone`, `/update_zone_params`, `/reorder_zones`
  - `/save_path`, `/delete_path`
  - `/save_layout`, `/load_layout`, `/delete_layout`
  - `/set_max_speed`, `/set_safety_override`
  - `/get_zones`, `/get_paths`, `/get_layouts`
  - `/navigate_to_goal_pose`
- Private/public actions:
  - private target actions for arbitrator forwarding
  - `GoToZone` action server
  - `FollowPath` action server
- Downstream clients:
  - Nav2 `NavigateToPose`
  - Nav2 `FollowPath`
  - controller `SetMotionIntent`
  - controller parameter services
  - safety override service
  - shelf enable/commit/set-parameter services
- Publishes:
  - visualization markers
  - active path visualization
  - docking twist commands
  - navigation lock override
- Critical callbacks and methods:
  - `goal_pose_callback`
  - `execute_go_to_zone`
  - `_execute_follow_path_segmented`
  - `_execute_goal_pose_handoff_follow_path`
  - `_execute_shelf_straight_insertion`
- Internal state:
  - DB-backed zones/paths/layouts cache
  - shelf status cache
  - estop/obstacle/override state
  - docking motion epoch / lease state
- Failure modes:
  - TF unavailable
  - BT navigator inactive
  - shelf candidate unstable
  - obstacle wait timeout
  - docking frame mismatch or insufficient opening width
- Debug commands:
  - `ros2 action info /go_to_zone`
  - `ros2 action info /zone_follow_path`
  - `ros2 topic echo /shelf/refined_status_json`
  - `ros2 topic echo /visualization_marker_array`

#### `mission_manager`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/mission_manager.py`
- Purpose: Sequenced mission execution over multiple named zones
- Persistent state:
  - stored in SQLite
  - legacy fallback from `~/mission_state.yaml`
- Services:
  - `/mission/start_sequence`
  - `/mission/stop_sequence`
  - `/mission/sequence_status`
  - `/mission/status`
  - `/mission/resume`
  - `/mission/clear`
- Action client:
  - `GoToZone` through public arbitrator ingress
- Side dependencies:
  - shelf detector enable/commit/set-parameter services
  - safety controller parameter updates
  - lift status topic and action mappings
- Failure modes:
  - E-stop interruption
  - zone action timeout
  - shelf recognition timeout
  - mission persistence mismatch

#### `safety_controller`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/safety_controller.py`
- Purpose: Final motion gate and safety-state publisher
- Input:
  - `/cmd_vel_mux_out`
  - `/amcl_pose`
  - `/scan_combined_cloud`
  - optional combined scan topic
  - `/scan`
  - `/scan2`
  - `/control_mode`
- Output:
  - final cmd_vel topic
  - `/set_estop`
  - `/safety/localization_invalid`
  - `/safety/obstacle_stop_active`
  - `/safety/override_active`
  - `/safety/nav2_keepout_active`
  - `/safety/nav2_keepout_direction`
  - `/safety/nav2_speed_limit_percent`
  - `/safety/debug_markers` (MarkerArray for RVIZ)
- Services:
  - `safety/emergency_stop`
  - `safety/override`
  - `safety/status`
  - `safety/clear_state`
- Parameters:
  - `raw_scan_self_echo_range_m`: ignore echoes within this range for raw scans
  - `raw_scan_opening_half_angle_deg`: angular width for sector-based raw scan gating
  - `obstacle_emergency_stop_distance_m`: closer threshold for immediate hard stop
  - `safety_debug_enabled`: toggles MarkerArray publishing
- Timers:
  - `safety_check_callback`
  - `_publish_estop_state`
- Important assumptions:
  - sensor QoS must be `BEST_EFFORT`
  - merged point-cloud is preferred over raw scans
  - localization stop is effectively zero-confidence only
- Failure modes:
  - stale or missing merged scan
  - TF transform failure into base frame
  - incorrect base-frame configuration
  - deprecated parameters `disable_autonomous_safety_stop` and `lenient_in_manual` now hard-fail startup

#### `map_manager`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/map_manager.py`
- Purpose: canonical map upload and active-map switching
- Services:
  - `/map_manager/upload_map`
  - `/map_manager/set_active_map`
  - `/map_manager/get_active_map`
- Side effects:
  - copies maps into canonical maps dir
  - rewrites `active_map_config.yaml`
  - prepares dotted-truth metadata

#### `map_layer_manager`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/map_layer_manager.py`
- Purpose: manages filter-layer objects for keepout/restricted/slow zones
- Services:
  - `/map_layers/get`
  - `/map_layers/add`
  - `/map_layers/delete`
  - `/map_layers/clear`
- Backing store: DB table `map_layers`

#### `map_editor_manager`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/map_editor_manager.py`
- Purpose: editor preview/staging/save/export flow for the integrated map editor
- Services:
  - `/map_editor/preview`
  - `/map_editor/overwrite`
  - `/map_editor/save_current`
  - `/map_editor/reload`
  - `/map_editor/export`
- Runtime state:
  - `.map_editor_stage.png`
  - `.map_editor_stage.yaml`

#### `settings_manager`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/settings_manager.py`
- Purpose: persists UI mappings
- Services:
  - `/settings/get_mappings`
  - `/settings/save_mappings`
- Backing store: DB table `ui_mappings`
- Legacy fallback: YAML migration

#### `stack_manager`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/stack_manager.py`
- Purpose: process-level owner of Nav2/SLAM stack lifecycle
- Services:
  - `/stack/set_mode`
  - `/stack/status`
  - `/stack/shutdown`
- Clients:
  - Nav2 lifecycle state services
  - `ManageLifecycleNodes`
- Runtime role:
  - subprocess launcher
  - owner lock manager
  - health poller

#### `keepout_zone_publisher`

- Package: `next_ros2ws_core`
- Source: `src/next_ros2ws_core/src/keepout_zone_publisher.py`
- Purpose: publishes costmap filter masks derived from DB layers plus dynamic safety overlays
- Publishes:
  - `/costmap_filter_info`
  - `/speed_filter_info`
  - `/keepout_filter_mask`
  - `/speed_filter_mask`
  - `/safety/nav2_filter_bridge_ready`
- Subscribes:
  - `/map`
  - `/safety/nav2_keepout_active`
  - `/safety/nav2_keepout_direction`
  - `/safety/nav2_speed_limit_percent`

### 8.2 Tool Nodes

#### `scan_merger`

- Source: `src/next_ros2ws_tools/src/scan_merger.py`
- Inputs: `/scan`, `/scan2`
- Outputs: `scan_combined`, `scan_combined_cloud`
- Core behavior:
  - approximate front/rear pairing
  - TF projection into one frame
  - optional gap fill and beam-footprint fill
  - partial fallback if one side is late

#### `auto_reloc`

- Source: `src/next_ros2ws_tools/src/auto_reloc.py`
- Service: `/auto_relocate`
- Inputs:
  - `/map`
  - `/keepout_filter_mask`
  - `/scan`
  - `/scan2`
  - `/amcl_pose`
  - `/initialpose`
- Output:
  - publishes new `/initialpose`
- Notes:
  - keepout-aware
  - dual-scan bundling
  - multi-resolution sampling
  - optional particle refinement

#### `db_viewer`

- Source: `src/next_ros2ws_tools/src/db_viewer.py`
- Purpose: simple HTTP inspector for SQLite tables

Other tool nodes:

- `scan_deskewer.py`
- `slam_scan_gate.py`
- `odom_tf_bridge.py`
- `tf_topic_relay.py`

These are utilities and are not in the main launch path by default.

### 8.3 Web Node

#### `zone_web_ui`

- Package: `next_ros2ws_web`
- Source: `src/next_ros2ws_web/src/zone_web_ui.py`
- Runtime structure:
  - starts Flask
  - creates `RosBridge`
  - runs a `MultiThreadedExecutor`
- Pages:
  - `/dev`
  - `/user`
  - `/editor`
  - `/device-config`
- API categories:
  - maps
  - zones
  - paths
  - path mode
  - missions
  - safety
  - stack
  - SLAM
  - shelf detection
  - editor
  - settings
  - robot profiles
  - recognition templates
  - auth, permissions, and session state
  - user management and database download
  - robot network status, Wi‑Fi scan/connect, and interface configuration
  - test mode

### 8.4 Shelf Nodes

#### Recognition Templates & Physical Modeling
The `next_ros2ws_core` manages a database of Recognition Templates. 
- **Shelf Height & Lift Modeling:** Templates define physical parameters including `width`, `depth`, and **`height`**. The frontend uses the shelf's physical height to calculate an estimated lift travel time using the formula: $t = 53 \times (D/4.5) \times (300/RPM)$, where $D$ is the distance from the baseline (24.5cm) to the shelf height. This interval is used by the `MissionManager` during the `lift_up` and `lift_down` actions.

#### `shelf_detector`

- Source: `src/next2_shelf_simple/next2_shelf_simple/shelf_detector.py`
- Inputs: one scan topic
- Outputs: `/shelf/status_json`
- Services:
  - `/shelf/commit`
  - `/shelf/set_enabled`
- Notes:
  - intensity-threshold based
  - transforms detections into `base_frame`
  - produces committed/live poses

#### `shelf_geometric_refiner`

- Source: `src/next2_shelf_simple/next2_shelf_simple/shelf_geometric_refiner.py`
- Inputs:
  - `/shelf/status_json`
  - `/scan`
- Output:
  - `/shelf/refined_status_json`
- Role:
  - validates and refines the raw detector pose using scan geometry

#### `shelf_inserter`

- Source: `src/next2_shelf_simple/next2_shelf_simple/shelf_inserter.py`
- Status:
  - explicitly deprecated in code
- Note:
  - the main insertion logic now lives in `zone_manager` plus `docking_*` helpers

## 9. Topics, Services, Actions, And Frames

### 9.1 Core Topics

| Topic | Type | Producer | Consumer |
|---|---|---|---|
| `/control_mode` | `std_msgs/String` | `control_mode_manager` | `mode_switcher`, `safety_controller`, `RosBridge` |
| `/cmd_vel` | `geometry_msgs/Twist` | Nav2 | `twist_mux` |
| `/cmd_vel_joy` | `geometry_msgs/Twist` | teleop / UI manual command | `twist_mux` |
| `/cmd_vel_tracker` | `geometry_msgs/Twist` | mission / sequence helpers | `twist_mux` |
| `/cmd_vel_mux_out` | `geometry_msgs/Twist` | `twist_mux` | `safety_controller` |
| `/wheel_controller/cmd_vel_unstamped` | `geometry_msgs/Twist` | `safety_controller` | hardware |
| `/scan` | `sensor_msgs/LaserScan` | front LiDAR | safety, scan merger, relocalizer |
| `/scan2` | `sensor_msgs/LaserScan` | rear LiDAR | safety, scan merger, relocalizer |
| `/scan_combined` | `sensor_msgs/LaserScan` | `scan_merger` | optional safety/UI consumers |
| `/scan_combined_cloud` | `sensor_msgs/PointCloud2` | `scan_merger` | safety, UI overlay |
| `/safety/debug_markers` | `visualization_msgs/MarkerArray` | `safety_controller` | RVIZ |
| `/amcl_pose` | `geometry_msgs/PoseWithCovarianceStamped` | AMCL | safety, UI, relocalizer |
| `/map` | `nav_msgs/OccupancyGrid` | `map_server` or `slam_toolbox` | UI, keepout publisher, relocalizer |
| `/plan` | `nav_msgs/Path` | Nav2 | UI |
| `/global_plan` | `nav_msgs/Path` | Nav2 | UI |
| `/shelf/status_json` | `std_msgs/String` | `shelf_detector` | mission manager, UI |
| `/shelf/refined_status_json` | `std_msgs/String` | `shelf_geometric_refiner` | zone manager |
| `/set_estop` | `std_msgs/Bool` | `safety_controller` | zone manager, mission manager, UI |

### 9.2 Custom Actions

| Action | File | Owner | Purpose |
|---|---|---|---|
| `GoToZone` | `src/next_ros2ws_interfaces/action/GoToZone.action` | `navigation_arbitrator` public, `zone_manager` private | Navigate to a named zone |
| `FollowPath` | `src/next_ros2ws_interfaces/action/FollowPath.action` | `navigation_arbitrator` public, `zone_manager` private | Follow semantic waypoint path with optional shelf checks and path-mode context |

### 9.3 Key Custom Services

| Category | Services |
|---|---|
| Zone/path/layout CRUD | `SaveZone`, `DeleteZone`, `UpdateZoneParams`, `ReorderZones`, `GetZones`, `SavePath`, `DeletePath`, `GetPaths`, `SaveLayout`, `LoadLayout`, `DeleteLayout`, `GetLayouts` |
| Map/editor | `UploadMap`, `SetActiveMap`, `GetActiveMap`, `GetEditorMapPreview`, `OverwriteEditorMap`, `SaveCurrentMap`, `ReloadEditorMap`, `ExportEditorMap`, `GetMapLayers`, `AddMapLayerObject`, `DeleteMapLayerObject`, `ClearMapLayer` |
| Runtime control | `SetControlMode`, `SetMaxSpeed`, `SetSafetyOverride`, `SetMotionIntent`, `SetStackMode` |
| Mission/navigation | `RequestNavigation`, `CancelNavigation`, `StartSequence`, `StopSequence`, `GetSequenceStatus`, `GetMissionStatus`, `ResumeMission`, `ClearMissionState` |
| Settings | `GetUiMappings`, `SaveUiMappings` |

### 9.4 Frames And TF Assumptions

Common frames:

- `map`
- `odom`
- `base_footprint`
- `base_link`
- `laser_front_frame`
- `laser_rear_frame`
- `imu_link`
- `face_link`

Important assumptions:

- Nav2 configs use `base_footprint` as the robot base frame.
- Some tools and defaults still use `base_link`.
- `auto_reloc` default config uses `base_link`, but `zone_nav_ui.launch.py` overrides it to `base_footprint`.
- Safety and shelf components rely on TF availability between sensor frames and the chosen base frame.

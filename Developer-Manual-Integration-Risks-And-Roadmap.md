# Developer Manual: Integration, Risks, Roadmap, And Appendix

Part of the [Developers Guide](Developers-Guide).

## 19. Integration Points

### 19.1 External Hardware

- wheel control: `/wheel_controller/cmd_vel_unstamped`
- ros2_control plugin: `next_motor_interface/KincoHardwareInterface`
- joystick: `joy_node` and `teleop_twist_joy`
- camera: `v4l2_camera`
- lift motor: `/lift/cmd_rpm`

### 19.2 Sensor Ingress

- front LiDAR: `/scan`
- rear LiDAR: `/scan2`
- localization pose: `/amcl_pose`
- odometry: `/odometry/filtered`
- TF: `/tf`, `/tf_static`

### 19.3 Motor Command Production

- Nav2 publishes `/cmd_vel`
- UI/manual paths publish `/cmd_vel_joy`
- mission helper paths may publish `/cmd_vel_tracker`
- `twist_mux` resolves to `/cmd_vel_mux_out`
- `safety_controller` writes final wheel command

### 19.4 Safety Override Points

- `safety_controller` E-stop and override services
- UI routes in `zone_web_ui.py`
- dynamic costmap filters in `keepout_zone_publisher`

### 19.5 Map Integration

- active map load/switch: `map_manager`
- map raster consumption: `map_server`, `RosBridge`, `map_editor_manager`, `keepout_zone_publisher`, `auto_reloc`
- live map rendering fallback/static map rendering: `RosBridge`

### 19.6 Settings And Parameter Editing

- UI mapping persistence: `settings_manager`
- runtime Nav2 parameter editing: `RosBridge`
- profile deployment and rollback: `RosBridge`

### 19.7 Logging And Operational Events

- standard ROS logs from each node
- structured event log from `next_ops.record_event()`
- stack logs under `log/stack_manager`
- optional DB viewer on port 8000

## 20. Technical Debt And Risk Areas

### 20.1 Large Monoliths

- `src/next_ros2ws_web/src/ros_bridge.py` is 13,896 lines.
- `src/next_ros2ws_core/src/zone_manager.py` is 8,563 lines.
- `src/next_ros2ws_web/src/zone_web_ui.py` is 2,785 lines.
- `src/next_ros2ws_core/src/safety_controller.py` is 1,570 lines.
- `src/next_ros2ws_core/src/mission_manager.py` is 1,538 lines.

These files mix policy, I/O, storage, orchestration, and utility logic. They are the main refactor targets.

### 20.2 Outdated Or Suspicious Artifacts

- `src/map_editor/` is `COLCON_IGNORE`d and appears legacy.
- `src/ui_ws/README.md` describes an older architecture and old package names.
- `src/ui_ws/launch/waypoints_follow.launch.py` is only a compatibility alias, not a distinct bringup path.
- `src/ui_ws/worlds/small_warehouse.world` now exists, but it is intentionally minimal and may not match production simulation needs.

### 20.3 Parameter Sprawl

- `robot.yaml` is very large and mixes many unrelated subsystems.
- `zone_manager` declares a very large number of parameters directly.
- Some parameters are marked legacy/no-op but still present.

### 20.4 Duplicate Or Overlapping Logic

- two dotted-map implementations exist
- workspace-root resolution is reimplemented in multiple files
- legacy YAML fallback logic is repeated across managers
- both Flask endpoints and websocket ROS are used for UI integration

### 20.5 Security Risks

- deployments can unintentionally run with dev auth disabled if `NEXT_DEV_UI_PASSWORD` or a local override is not set
- automatic creation of default admin credentials
- session secret has an unsafe fallback

### 20.6 Test Gaps

- no tests for `zone_manager`
- no tests for `safety_controller`
- no tests for `stack_manager`
- no tests for launch flows

### 20.7 Generated Artifacts In Source

- `src/ui_ws/config/robot_profiles/artifacts/...` contains generated URDF artifacts
- build/install/log trees exist in repo working tree
- mirrored robot profile files can drift from DB-backed source

## 21. Developer Roadmap

### 21.1 Immediate Cleanup

- split `RosBridge` into profile, map, path, safety, and diagnostics services
- split `zone_manager` into CRUD, path execution, shelf docking, and visualization modules
- remove or quarantine unused/legacy launch files and the ignored standalone map editor
- replace plaintext dev password handling

### 21.2 Short-Term Improvements

- add integration tests for `zone_manager` path execution
- add behavioral tests for `safety_controller`
- add replay-based tests for `scan_merger` and `auto_reloc`
- centralize workspace-root and canonical-path resolution

### 21.3 Medium-Term Improvements

- formalize a smaller public API between Flask routes and ROS/domain services
- move robot-profile deployment logic out of `RosBridge`
- isolate mission and docking state machines into dedicated modules
- generate developer API docs from interface definitions and route catalogs

### 21.4 Long-Term Architecture Improvements

- replace the giant in-process `RosBridge` object with smaller service adapters
- move toward a typed backend API layer separate from Flask
- reduce dependence on legacy YAML fallback files
- create a proper simulation test asset pack tracked in-repo

### 21.5 Recommended Next Developer Actions

1. Add end-to-end tests for `zone_manager` and `safety_controller`.
2. Decide whether `map_editor/` should be deleted, revived, or documented as unsupported.
3. Add deployment documentation for `NEXT_DEV_UI_PASSWORD` and `NEXT_OPERATOR_ACCESS_FILE`.
4. Expand `small_warehouse.world` into a realistic tracked simulation asset if simulation matters.
5. Refactor `RosBridge` and `zone_manager` before adding large new features.

## 22. Glossary

| Term | Meaning |
|---|---|
| AMCL | Adaptive Monte Carlo Localization |
| BT | Behavior Tree |
| Dotted truth map | UI-friendly dotted-wall map derived from occupancy map metadata |
| Handoff | Transition from Nav2 path control to local shelf insertion control |
| Keepout filter | Nav2 costmap filter that marks forbidden occupancy |
| Path mode | UI path graph mode that uses stored path metadata and POIs |
| RPP | Regulated Pure Pursuit |
| Shelf candidate | Live detector/refiner shelf pose before commit |
| Stack mode | Whether the managed stack is in `nav`, `slam`, or `stop` mode |
| Twist mux | Priority multiplexer for velocity commands |

## 23. Appendix

### 23.1 Important File Index

#### Bringup And Config

| Path | Purpose | Notes |
|---|---|---|
| `src/ui_ws/launch/zone_nav_ui.launch.py` | Main runtime bringup | Primary operational launch |
| `src/ui_ws/launch/navigation.launch.py` | Direct Nav2 bringup | Useful for isolating navigation |
| `src/ui_ws/launch/nav2_bringup_wrapper.launch.py` | Wrapper around nav2_bringup | Reads active map config |
| `src/ui_ws/launch/localization_launch.py` | AMCL localization launch | Standard Nav2-style |
| `src/ui_ws/launch/slam.launch.py` | SLAM launch | Minimal path |
| `src/ui_ws/launch/launch_sim.launch.py` | Simulation bringup | Missing world asset risk |
| `src/ui_ws/config/robot.yaml` | Main custom-node config | High-risk tuning file |
| `src/ui_ws/config/nav2_params.yaml` | Nav2 config | High-risk tuning file |
| `src/ui_ws/config/mapper_params_online_async.yaml` | SLAM config | Used by slam launches |
| `src/ui_ws/config/twist_mux.yaml` | Velocity arbitration | Lock priority sensitive |
| `src/ui_ws/config/path_metadata.yaml` | Path-mode metadata | UI-owned |
| `src/ui_ws/config/robot_profiles/robot1.yaml` | Default profile mirror | Mixed runtime/source concerns |
| `src/ui_ws/urdf/robot.urdf.xacro` | Entry URDF | Switches sim vs hardware |
| `src/ui_ws/urdf/robot_core.xacro` | Core body geometry | Canonical chassis dimensions |
| `src/ui_ws/urdf/lidar.xacro` | Dual-LiDAR frames and Gazebo sensors | Critical frame definitions |
| `src/ui_ws/scripts/verify_my_bot_source.py` | install/source drift checker | Keep using it |
| `src/ui_ws/scripts/sync_workspace_mirror.py` | nested mirror sync | Important for workspace hygiene |

#### Core Package

| Path | Purpose | Modification Guidance |
|---|---|---|
| `src/next_ros2ws_core/src/db_manager.py` | SQLite schema and CRUD | Safe if you preserve schema compatibility |
| `src/next_ros2ws_core/src/control_mode_manager.py` | Canonical mode topic | Low-risk |
| `src/next_ros2ws_core/src/mode_switcher.py` | `twist_mux` lock policy | Small file, high behavioral impact |
| `src/next_ros2ws_core/src/navigation_arbitrator.py` | Public nav serialization | Medium size, high coordination impact |
| `src/next_ros2ws_core/src/mission_manager.py` | Sequence execution | High-risk orchestration |
| `src/next_ros2ws_core/src/safety_controller.py` | Final motion safety gate | Safety-critical |
| `src/next_ros2ws_core/src/zone_manager.py` | Navigation semantics and docking | Highest-risk file in repo |
| `src/next_ros2ws_core/src/map_manager.py` | Active map manager | Safe if path resolution preserved |
| `src/next_ros2ws_core/src/map_layer_manager.py` | Filter object store | Moderate |
| `src/next_ros2ws_core/src/map_editor_manager.py` | Integrated editor staging | Moderate |
| `src/next_ros2ws_core/src/settings_manager.py` | UI mapping persistence | Low to moderate |
| `src/next_ros2ws_core/src/stack_manager.py` | Nav/SLAM subprocess owner | High startup/debug impact |
| `src/next_ros2ws_core/src/keepout_zone_publisher.py` | Costmap filter masks | High navigation impact |
| `src/next_ros2ws_core/src/topic_catalog.py` | Endpoint defaults | Update here before hardcoding new topics |
| `src/next_ros2ws_core/src/action_registry.py` | Action-node defaults | Used by UI and mission actions |
| `src/next_ros2ws_core/src/docking_*.py` | Docking helper logic | Prefer isolated tests before editing |

#### Web Package

| Path | Purpose | Modification Guidance |
|---|---|---|
| `src/next_ros2ws_web/src/zone_web_ui.py` | Flask app and route catalog | Keep routes thin |
| `src/next_ros2ws_web/src/ros_bridge.py` | Application service layer | Refactor before large feature additions |
| `src/next_ros2ws_web/src/next_ops.py` | permissions, events, model validation, bundle generation | Good home for non-ROS helper logic |
| `src/next_ros2ws_web/src/dotted_map.py` | advanced dotted rendering | Algorithmic, UI-only |
| `src/next_ros2ws_web/web/templates/*.html` | UI pages | Existing UI is server-rendered HTML |
| `src/next_ros2ws_web/web/static/resources/operator_access.yaml` | tracked auth stub | Keep secret-free; use env/local override |

#### Tools Package

| Path | Purpose | Notes |
|---|---|---|
| `src/next_ros2ws_tools/src/scan_merger.py` | dual-LiDAR union scan/cloud | Runtime-critical for safety/UI |
| `src/next_ros2ws_tools/src/auto_reloc.py` | relocalization algorithm | Large tuning surface |
| `src/next_ros2ws_tools/src/scan_deskewer.py` | deskew LaserScan | Not in default launch |
| `src/next_ros2ws_tools/src/slam_scan_gate.py` | keyframe-like SLAM scan gating | Optional tooling |
| `src/next_ros2ws_tools/src/odom_tf_bridge.py` | Odometry to TF bridge | Helper only |
| `src/next_ros2ws_tools/src/tf_topic_relay.py` | TF topic relay/filter | Helper only |
| `src/next_ros2ws_tools/src/db_viewer.py` | simple DB HTTP viewer | Operational tool |

#### Shelf Package

| Path | Purpose | Notes |
|---|---|---|
| `src/next2_shelf_simple/next2_shelf_simple/shelf_detector.py` | raw shelf detector | Main detector |
| `src/next2_shelf_simple/next2_shelf_simple/shelf_geometric_refiner.py` | refined detector | Main refined output |
| `src/next2_shelf_simple/next2_shelf_simple/shelf_docking.py` | geometry/planning helpers | Pure logic, good test target |
| `src/next2_shelf_simple/next2_shelf_simple/shelf_inserter.py` | deprecated inserter | Avoid extending |

#### Legacy Or Low-Signal Files

| Path | Status | Note |
|---|---|---|
| `src/ui_ws/launch/waypoints_follow.launch.py` | compatibility alias | keep only if legacy callers still exist |
| `src/map_editor/COLCON_IGNORE` | ignored | package not built in normal workspace |
| `src/map_editor/src/map_editor_server.py` | legacy/standalone | now resolves map path dynamically |
| `src/next_ros2ws_core/scripts/verify_db.py` | ad hoc debug script | verify before relying on it |
| `src/next_ros2ws_tools/setup.py` | package metadata | license now matches `package.xml` |

### 23.2 Tests Index

| Path | Scope |
|---|---|
| `src/next_ros2ws_core/test/test_docking_gate.py` | docking pre-entry qualification |
| `src/next_ros2ws_core/test/test_docking_insertion_controller.py` | insertion controller behavior |
| `src/next_ros2ws_core/test/test_docking_motion_gate.py` | lease/epoch motion gating |
| `src/next_ros2ws_core/test/test_docking_supervisor.py` | docking supervisor state |
| `src/next_ros2ws_web/test/test_next_ops.py` | robot-model and bundle generation helpers |
| `src/next_ros2ws_web/test/test_next_routes.py` | selected route behavior |
| `src/next_ros2ws_web/test/test_profile_storage.py` | profile storage migration/mirroring |

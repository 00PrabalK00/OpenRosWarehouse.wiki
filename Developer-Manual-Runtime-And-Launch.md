# Developer Manual: Runtime And Launch

Part of the [Developers Guide](Developers-Guide).

## 5. Runtime Architecture

### 5.1 Nodes Started By `zone_nav_ui.launch.py`

| Node | Package | Source | Runtime Role |
|---|---|---|---|
| `zone_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/zone_manager.py` | Zone, path, layout semantics; shelf handoff; private action owner |
| `navigation_arbitrator` | `next_ros2ws_core` | `src/next_ros2ws_core/src/navigation_arbitrator.py` | Serializes public navigation ingress |
| `control_mode_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/control_mode_manager.py` | Canonical `/control_mode` source |
| `mission_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/mission_manager.py` | Sequences zone missions |
| `safety_controller` | `next_ros2ws_core` | `src/next_ros2ws_core/src/safety_controller.py` | Command gate and safety state |
| `scan_merger` | `next_ros2ws_tools` | `src/next_ros2ws_tools/src/scan_merger.py` | Dual-LiDAR union scan/cloud |
| `shelf_detector` | `next2_shelf_simple` | `src/next2_shelf_simple/next2_shelf_simple/shelf_detector.py` | Reflector hotspot shelf detection |
| `shelf_geometric_refiner` | `next2_shelf_simple` | `src/next2_shelf_simple/next2_shelf_simple/shelf_geometric_refiner.py` | Shelf pose refinement and validation |
| `auto_reloc` | `next_ros2ws_tools` | `src/next_ros2ws_tools/src/auto_reloc.py` | Keepout-aware correlative relocalization |
| `map_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/map_manager.py` | Active map and upload/switch operations |
| `map_layer_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/map_layer_manager.py` | Editable keepout/slow/restricted layers |
| `map_editor_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/map_editor_manager.py` | Integrated map editor staging |
| `settings_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/settings_manager.py` | UI mappings persistence |
| `stack_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/stack_manager.py` | Starts/stops Nav2 or SLAM |
| `keepout_zone_publisher` | `next_ros2ws_core` | `src/next_ros2ws_core/src/keepout_zone_publisher.py` | Publishes Nav2 costmap filter masks |
| `rosbridge_websocket` | `rosbridge_server` | external | Browser ROSLIB websocket bridge |
| `zone_web_ui` | `next_ros2ws_web` | `src/next_ros2ws_web/src/zone_web_ui.py` | Flask UI + in-process `RosBridge` |
| `mode_switcher` | `next_ros2ws_core` | `src/next_ros2ws_core/src/mode_switcher.py` | Applies `twist_mux` locks |
| `twist_mux` | external | config-driven | Resolves velocity-source priority |
| `db_viewer` | `next_ros2ws_tools` | `src/next_ros2ws_tools/src/db_viewer.py` | Optional HTTP view of SQLite |

### 5.2 Nav2/Localization/SLAM Nodes

These are not started by default in `zone_nav_ui.launch.py`; they are spawned through `stack_manager` or launched separately:

- `map_server`
- `amcl`
- `planner_server`
- `controller_server`
- `local_costmap`
- `global_costmap`
- `behavior_server`
- `bt_navigator`
- `lifecycle_manager_localization`
- `lifecycle_manager_navigation`
- `slam_toolbox`

### 5.3 Runtime Communication Diagram

```mermaid
flowchart TB
    UI[Flask routes in zone_web_ui.py]
    RB[RosBridge]
    NAVARB[navigation_arbitrator]
    ZM[zone_manager]
    MM[mission_manager]
    SAFETY[safety_controller]
    MUX[twist_mux]
    CTRL[Nav2 controller_server]
    NAV2[Nav2 actions]
    DB[(robot_data.db)]
    FILTERS[keepout_zone_publisher]

    UI --> RB
    RB --> NAVARB
    RB --> MM
    RB --> ZM
    RB --> SAFETY
    RB --> FILTERS
    ZM --> NAV2
    NAVARB --> ZM
    MM --> NAVARB
    CTRL --> MUX
    RB --> MUX
    MUX --> SAFETY
    SAFETY --> FILTERS
    ZM <--> DB
    MM <--> DB
    RB <--> DB
```

## 6. Launch System

### 6.1 Primary Launch Files

| File | Role | Developer Notes |
|---|---|---|
| `src/ui_ws/launch/zone_nav_ui.launch.py` | Main management-plane launch | Core runtime plus `stack_manager`, web UI, rosbridge, twist mux |
| `src/ui_ws/launch/navigation.launch.py` | Direct Nav2 bringup | Manual Nav2 start without `stack_manager` |
| `src/ui_ws/launch/nav2_bringup_wrapper.launch.py` | Wrapper around `nav2_bringup/bringup_launch.py` | Reads active map config and rewrites BT XML params |
| `src/ui_ws/launch/localization_launch.py` | `map_server` + `amcl` | Standard localization-only bringup |
| `src/ui_ws/launch/slam.launch.py` | `slam_toolbox` bringup | Minimal SLAM |
| `src/ui_ws/launch/online_async_launch.py` | Alternative SLAM toolbox launch | More defensive param-file handling |
| `src/ui_ws/launch/rsp.launch.py` | Robot state publisher | Selects Gazebo vs real hardware xacro path via `sim_mode` |
| `src/ui_ws/launch/launch_sim.launch.py` | Simulation stack | Gazebo + joystick + twist mux + safety |
| `src/ui_ws/launch/joystick.launch.py` | `joy_node` + `teleop_twist_joy` | Remaps teleop to `/cmd_vel_joy` |
| `src/ui_ws/launch/mode_switcher.launch.py` | `control_mode_manager` + `mode_switcher` | Standalone control-mode launch |
| `src/ui_ws/launch/safety_controller.launch.py` | Safety only | Loads `robot.yaml` |
| `src/ui_ws/launch/camera.launch.py` | `v4l2_camera` launch | Fixed 640x480 config, single namespace |
| `src/next2_shelf_simple/launch/shelf_inserter_launch.py` | Deprecated shelf inserter | Not the current main docking path |
| `src/ui_ws/launch/waypoints_follow.launch.py` | Compatibility wrapper | Forwards legacy callers to `navigation.launch.py` |

### 6.2 Main Bringup Flow

`zone_nav_ui.launch.py` is the operational entry point. It:

- Declares runtime arguments like `stack_startup_mode`, `db_path`, `enable_auto_reloc`, `enable_shelf_detector`, and `rosbridge_port`.
- Starts all custom management and UI nodes.
- Starts `twist_mux`.
- Does not directly start Nav2 or SLAM.
- Delegates stack mode to `stack_manager`.

### 6.3 `stack_manager` Behavior

`stack_manager.py`:

- Resolves the bringup package share path.
- Finds `install/local_setup.bash`.
- Owns an `owner.lock` file under `log/stack_manager`.
- Starts Nav2 or SLAM subprocesses with shell commands.
- Polls Nav2 lifecycle state.
- Exposes:
  - `/stack/set_mode`
  - `/stack/status`
  - `/stack/shutdown`

### 6.4 Simulation Bringup

`launch_sim.launch.py` composes:

- `rsp.launch.py` with `sim_mode:=true`
- `joystick.launch.py`
- `twist_mux`
- `safety_controller`
- `gazebo_ros/gazebo.launch.py`
- `spawn_entity.py`
- controller spawners for `joint_broad` and `diff_cont`

Notes:

- `launch_sim.launch.py` now has an in-repo default world at `src/ui_ws/worlds/small_warehouse.world`.
- The default world is intentionally minimal: ground plane, sun, and basic physics only.

## 7. Configuration And Parameters

### 7.1 Main Config Files

| File | Owner | Purpose |
|---|---|---|
| `src/ui_ws/config/robot.yaml` | Custom nodes | Main operator/developer parameter file for safety, scan merger, stack manager, shelf tuning, path semantics |
| `src/ui_ws/config/nav2_params.yaml` | Nav2 | AMCL, controller server, costmaps, behavior tree defaults |
| `src/ui_ws/config/mapper_params_online_async.yaml` | `slam_toolbox` | Online async SLAM tuning |
| `src/ui_ws/config/twist_mux.yaml` | `twist_mux` | Velocity-source priorities and locks |
| `src/ui_ws/config/active_map_config.yaml` | `map_manager` | Active map filename |
| `src/ui_ws/config/path_metadata.yaml` | `RosBridge` | Path-mode graph edges and loop metadata |
| `src/ui_ws/config/robot_profiles/registry.yaml` | `RosBridge` | Active robot-profile selection mirror |
| `src/ui_ws/config/robot_profiles/robot1.yaml` | `RosBridge` | Default robot profile mirror |
| `src/next_ros2ws_tools/config/relocalization_params.yaml` | `auto_reloc` | Relocalization tuning |
| `src/next_ros2ws_web/web/static/resources/operator_access.yaml` | `zone_web_ui` | Tracked auth stub and override instructions |

### 7.2 `robot.yaml`

`src/ui_ws/config/robot.yaml` is the most important custom-node parameter file. It includes sections for:

- `scan_merger`
- `safety_controller`
- `zone_manager`
- `stack_manager`
- shelf/refiner tuning

Important characteristics:

- The file is a large cross-package parameter bundle.
- Nodes ignore sections that do not match their name.
- It contains many shelf handoff and path-follow tuning values.
- It also contains some legacy/no-op comments, for example parameters described as “legacy diagnostic only.”

High-risk areas in `robot.yaml`:

- Safety thresholds.
- Docking insertion and verification thresholds.
- Path corridor enforcement and retry policies.
- Any topic overrides that affect command routing.

### 7.3 `nav2_params.yaml`

This file configures:

- `amcl`
- `bt_navigator`
- `controller_server`
- `local_costmap`
- `global_costmap`
- behavior server and related Nav2 subsystems

Key facts:

- The active controller plugin is `next_nav2_controller::NextNav2Controller`.
- `controller_server.ros__parameters.FollowPath.control_mode` is currently `rpp`.
- Both costmaps use a keepout filter, and the filter info topic is expected to be `/costmap_filter_info`.

### 7.4 Active Map Resolution

The active map can come from:

1. `config/active_map_config.yaml`
2. `map_manager` service responses
3. fallback map selection logic in managers that scan the maps directory

Multiple files resolve and canonicalize the workspace root:

- `map_manager.py`
- `map_editor_manager.py`
- `nav2_bringup_wrapper.launch.py`
- `navigation.launch.py`
- `ros_bridge.py`

This repeated path-resolution logic is a maintenance risk.

### 7.5 Robot Profiles And Runtime Config

The robot-profile system is owned mostly by `RosBridge`.

Primary locations:

- Mirror YAMLs: `src/ui_ws/config/robot_profiles/`
- Runtime deploy root: `src/ui_ws/config/robot_runtime_config/`
- Deploy snapshots: `src/ui_ws/config/robot_runtime_config/snapshots/`
- Active deployed config: `src/ui_ws/config/robot_runtime_config/active/`
- Deploy registry: `src/ui_ws/config/robot_runtime_config/deploy_registry.yaml`

### 7.6 Security-Sensitive Config

`src/next_ros2ws_web/web/static/resources/operator_access.yaml` is now a tracked stub with no committed secret.

Current password resolution order in `zone_web_ui.py`:

1. `NEXT_DEV_UI_PASSWORD`
2. `NEXT_OPERATOR_ACCESS_FILE`
3. local untracked `operator_access.local.yaml`
4. tracked `operator_access.yaml`

If none of those sources provides a password, the dev-panel gate is effectively disabled.

### 7.7 Current Access Model

The main web entry flow is now role-based instead of relying only on the older password stub:

1. `/user` remains the operator-facing viewer workspace.
2. `/editor` and `/device-config` require editor-or-higher access.
3. `/dev` requires admin-or-higher access.
4. `zone_web_ui.py` stores the active session role in Flask session state and resolves permissions through `next_ops.py`.
5. User accounts are stored in the SQLite database managed by `next_ros2ws_core.db_manager`.

Important related APIs:

- `/api/next/login`
- `/api/next/logout`
- `/api/next/session`
- `/api/next/users`
- `/api/next/database/download`
- `/api/next/network/status`
- `/api/next/network/wifi/scan`
- `/api/next/network/wifi/connect`
- `/api/next/network/interface/configure`
- `/api/next/network/wifi/enabled`

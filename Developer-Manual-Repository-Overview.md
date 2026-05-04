# Developer Manual: Repository Overview

Part of the [Developers Guide](Developers-Guide).

## 1. Purpose Of This Manual

This manual is for developers maintaining the `OpenRosWarehouse` repository, not robot operators. It explains what is in the codebase, how the runtime is assembled, where state lives, what each package owns, how data moves through the system, and where changes are risky.

This repository is a ROS 2 warehouse robot stack with these major traits:

- A ROS 2 control plane built from custom Python nodes plus one custom Nav2 controller plugin.
- A Flask web application that embeds a ROS 2 node (`RosBridge`) and exposes a very large HTTP API.
- A SQLite-backed persistence model for zones, paths, layouts, UI mappings, robot profiles, mission state, recognition templates, action-point configuration, and users.
- A stack launcher pattern where the management plane comes up first and `stack_manager` launches Nav2 or SLAM as subprocesses later.
- A dual-LiDAR safety and relocalization pipeline.
- A shelf-docking pipeline built on zone semantics, detector/refiner outputs, and a local insertion controller.

Where behavior is unclear or inconsistent, this document says so explicitly.

## 2. Repository Overview

### 2.1 What The System Does

At runtime, the project combines:

- Navigation and localization through Nav2 and AMCL.
- Mapping through `slam_toolbox`.
- A custom navigation controller plugin in `next_nav2_controller`.
- Domain-specific mission, path, zone, safety, map, and configuration management in `next_ros2ws_core`.
- Web UI, robot-profile editing, settings, recognition template editing, and operational tooling in `next_ros2ws_web`.
- Scan-merging and relocalization helpers in `next_ros2ws_tools`.
- Shelf detection, geometric refinement, and docking geometry helpers in `next2_shelf_simple`.
- Bringup, URDF, maps, launch files, and config in `src/ui_ws` (`ugv_bringup`).

### 2.2 Top-Level Layout

```mermaid
flowchart TD
    repo[Repository Root]
    repo --> src[src/]
    repo --> desktop[desktop_app/]
    repo --> wiki[wiki/]
    repo --> extra[ExtraThings/]
    repo --> build[build/ install/ log/]

    src --> bringup[src/ui_ws = ugv_bringup]
    src --> core[src/next_ros2ws_core]
    src --> web[src/next_ros2ws_web]
    src --> tools[src/next_ros2ws_tools]
    src --> interfaces[src/next_ros2ws_interfaces]
    src --> navctrl[src/next_nav2_controller]
    src --> shelf[src/next2_shelf_simple]
    src --> legacy_editor[src/map_editor]
```

### 2.3 Workspace Model

The canonical colcon workspace root is the repository root, not `src/ui_ws`.

Important workspace details:

- `src/ui_ws` is a real package named `ugv_bringup`.
- `src/ui_ws/src/` is a nested mirror workspace, not the primary source of truth.
- `src/ui_ws/scripts/sync_workspace_mirror.py` keeps `src/ui_ws/src/<pkg>` symlinked to top-level `src/<pkg>`.
- `src/ui_ws/src/COLCON_IGNORE` is used to prevent duplicate package discovery when building from the repo root.
- `src/ui_ws/scripts/verify_my_bot_source.py` checks that `ugv_bringup` source payload matches its installed payload.

### 2.4 Packages

The repository contains eight ROS 2 packages:

| Package | Type | Role |
|---|---|---|
| `ugv_bringup` | `ament_cmake` | Launch files, URDF/Xacro, maps, robot config, operational scripts |
| `next_ros2ws_core` | `ament_python` | Safety, zones, missions, maps, stack control, DB-backed state managers |
| `next_ros2ws_web` | `ament_python` | Flask UI, ROS bridge, robot profile tooling, settings and deployment workflows |
| `next_ros2ws_tools` | `ament_python` | Relocalization, scan processing, TF helpers, DB viewer |
| `next_ros2ws_interfaces` | `ament_cmake` | Custom messages, services, actions |
| `next_nav2_controller` | `ament_cmake` | Custom Nav2 controller plugin |
| `next2_shelf_simple` | `ament_python` | Shelf detector, geometric refiner, docking geometry, deprecated inserter |
| `map_editor` | `ament_python` | Standalone legacy/alternate map editor, currently `COLCON_IGNORE`d |

### 2.5 Non-Package Directories

| Path | Purpose | Developer Notes |
|---|---|---|
| `desktop_app/` | Electron wrapper around the web UI | Thin client, not a rewrite |
| `wiki/` | GitHub wiki clone | This is the right place for long-form developer docs |
| `ExtraThings/` | Reference PDFs, notes, experiments | Not part of production runtime |
| `build/`, `install/`, `log/` | Colcon artifacts | Never treat as source |

## 3. System Architecture

### 3.1 Design Philosophy

The architecture is split into five practical layers:

1. Bringup layer: launch files, URDF, maps, Nav2/SLAM parameterization.
2. Runtime management layer: custom ROS 2 nodes for safety, navigation semantics, map state, missions, and stack control.
3. Web/API layer: Flask endpoints backed by an in-process ROS 2 node.
4. Persistence layer: SQLite plus a few YAML files used for active-map selection, legacy migration, path metadata, and mirrored robot profiles.
5. Hardware/sensor layer: LiDARs, wheel control, TF, ros2_control or Gazebo plugins, camera, joystick.

The most important architectural fact is this:

- `zone_nav_ui.launch.py` does not launch Nav2 or SLAM directly.
- It launches the management plane plus `stack_manager`.
- `stack_manager` later spawns the Nav2 or SLAM stack as subprocesses based on requested mode.

That delayed-spawn model affects startup order, debugging, health reporting, and change risk.

### 3.2 High-Level Runtime Architecture

```mermaid
flowchart LR
    Browser[Browser / Electron]
    Flask[zone_web_ui Flask app]
    Bridge[RosBridge node]
    Core[Core manager nodes]
    Stack[stack_manager]
    Nav2[Nav2 / AMCL / slam_toolbox]
    Safety[safety_controller]
    Mux[twist_mux]
    HW[Wheel driver or Gazebo diff drive]
    Lidar[scan / scan2]
    Merge[scan_merger]
    Shelf[shelf_detector + shelf_geometric_refiner]
    DB[(SQLite robot_data.db)]

    Browser --> Flask
    Flask --> Bridge
    Bridge <--> Core
    Bridge <--> Stack
    Core <--> DB
    Bridge <--> DB
    Stack --> Nav2
    Lidar --> Merge
    Lidar --> Safety
    Merge --> Safety
    Shelf --> Core
    Nav2 --> Mux
    Bridge --> Mux
    Core --> Mux
    Mux --> Safety
    Safety --> HW
```

### 3.3 Ownership Model

#### Control Ownership

- `control_mode_manager` owns the canonical `/control_mode` topic.
- `mode_switcher` converts control mode into `twist_mux` locks.
- `twist_mux` selects one velocity source.
- `safety_controller` is intended to be the sole writer to the final wheel command topic.
- `navigation_arbitrator` owns the public navigation ingress.
- `zone_manager` owns private navigation semantics and domain behavior.
- `mission_manager` owns sequencing state.
- `stack_manager` owns whether Nav2 or SLAM is running.

#### Data Ownership

- `DatabaseManager` owns persistent domain data in `~/DB/robot_data.db`.
- `map_manager` owns the active map selection and canonical maps directory resolution.
- `map_layer_manager` owns editable filter layer objects.
- `map_editor_manager` owns editor staging files `.map_editor_stage.png` and `.map_editor_stage.yaml`.
- `settings_manager` owns UI mappings persistence.
- `RosBridge` owns robot-profile storage, deployment snapshots, recognition templates, and many UI-facing cached views.

### 3.4 Persistent State Locations

| Location | Owner | Purpose |
|---|---|---|
| `~/DB/robot_data.db` | `DatabaseManager` | Primary runtime database |
| `src/ui_ws/config/active_map_config.yaml` | `map_manager` | Active map selection |
| `src/ui_ws/config/path_metadata.yaml` | `RosBridge` | Path-mode graph metadata and loop settings |
| `src/ui_ws/config/robot_profiles/*.yaml` | `RosBridge` mirror export | Robot profile mirrors and legacy import source |
| `src/ui_ws/config/robot_runtime_config/` | `RosBridge` | Deployment snapshots, active runtime config, deploy registry |
| `~/.next_ros2ws/next/events.jsonl` | `next_ops.py` | Structured event log |
| `~/mission_state.yaml` | `mission_manager` legacy fallback | Legacy migration source |
| `~/ui_mappings.yaml` | `settings_manager` legacy fallback | Legacy migration source |

### 3.5 Startup Flow

```mermaid
sequenceDiagram
    participant L as ros2 launch ugv_bringup zone_nav_ui.launch.py
    participant C as Core nodes
    participant S as stack_manager
    participant W as zone_web_ui
    participant R as RosBridge
    participant N as Nav2 or SLAM subprocess

    L->>C: start zone_manager, mission_manager, safety_controller, map managers, settings_manager
    L->>S: start stack_manager
    L->>W: start Flask + RosBridge process
    W->>R: instantiate RosBridge in-process
    S->>S: read startup_mode
    alt startup_mode=nav
      S->>N: spawn navigation.launch.py or nav2 bringup wrapper
    else startup_mode=slam
      S->>N: spawn slam.launch.py / online_async_launch.py
    else startup_mode=stop
      S-->>L: no nav stack started
    end
```

### 3.6 Normal Operation

Normal autonomous operation looks like this:

1. The UI or another client sends a navigation or mission request.
2. `RosBridge` calls services or actions on `navigation_arbitrator`, `mission_manager`, `zone_manager`, or `stack_manager`.
3. `navigation_arbitrator` serializes public navigation requests and forwards accepted goals to `zone_manager`.
4. `zone_manager` converts zone/path semantics into Nav2 `NavigateToPose` or `FollowPath` actions, plus local pre/post behaviors.
5. Nav2 generates `/cmd_vel`.
6. `twist_mux` resolves command priority.
7. `safety_controller` gates or zeros the command based on E-stop, obstacle conditions, and localization validity.
8. The final command is sent to `/wheel_controller/cmd_vel_unstamped` on hardware or `/diff_cont/cmd_vel_unstamped` in simulation.

### 3.7 Shutdown And Error Handling

- `stack_manager` exposes `/stack/shutdown`.
- `zone_web_ui` and `rosbridge_websocket` use `respawn=True` in launch.
- `safety_controller` publishes state continuously; if obstacle or E-stop conditions persist, zero-velocity is continuously reasserted.
- `navigation_arbitrator` prevents overlapping public goals rather than trying to merge them.
- `zone_manager` and `mission_manager` both contain retry and cancellation logic, but they do not share a common formal state machine.

## 4. Package Index

### 4.1 `ugv_bringup` (`src/ui_ws`)

Responsibility:

- System bringup.
- URDF/Xacro.
- Nav2 and SLAM parameterization.
- Active map and path metadata files.
- Workspace mirror and source-integrity tooling.

Read first:

- `src/ui_ws/launch/zone_nav_ui.launch.py`
- `src/ui_ws/launch/navigation.launch.py`
- `src/ui_ws/config/robot.yaml`
- `src/ui_ws/config/nav2_params.yaml`
- `src/ui_ws/urdf/robot.urdf.xacro`

Risk level:

- High. Changes here affect startup, sensor frames, Nav2 behavior, and command routing.

### 4.2 `next_ros2ws_core`

Responsibility:

- Runtime domain logic.
- Persistence access.
- Safety policy.
- Navigation semantics.
- Map management.
- Mission sequencing.
- Stack management.

Read first:

- `src/next_ros2ws_core/src/zone_manager.py`
- `src/next_ros2ws_core/src/safety_controller.py`
- `src/next_ros2ws_core/src/navigation_arbitrator.py`
- `src/next_ros2ws_core/src/mission_manager.py`
- `src/next_ros2ws_core/src/db_manager.py`

Risk level:

- Very high. `zone_manager.py` is the central semantic owner and is the single largest control-risk file in the repository.

### 4.3 `next_ros2ws_web`

Responsibility:

- Web routes.
- UI/API orchestration.
- Robot profile editing and deployment.
- Recognition template editing.
- Path-mode planning.
- Bridging UI requests into ROS service/action calls.

Read first:

- `src/next_ros2ws_web/src/zone_web_ui.py`
- `src/next_ros2ws_web/src/ros_bridge.py`
- `src/next_ros2ws_web/src/next_ops.py`

Risk level:

- Very high. `ros_bridge.py` is extremely large and has broad responsibility across settings, robot profiles, map APIs, path APIs, safety APIs, and diagnostics.

### 4.4 `next_ros2ws_tools`

Responsibility:

- Dual-LiDAR scan processing.
- Manual relocalization.
- TF helpers.
- Debugging and DB visibility.

Read first:

- `src/next_ros2ws_tools/src/scan_merger.py`
- `src/next_ros2ws_tools/src/auto_reloc.py`

Risk level:

- Medium to high. These nodes are algorithmic and sensitive to TF, timing, and QoS mismatches.

### 4.5 `next_ros2ws_interfaces`

Responsibility:

- Custom message/service/action contracts between UI, core, and custom control logic.

Risk level:

- High schema risk. Interface changes ripple into Python, C++, tests, and UI payloads.

### 4.6 `next_nav2_controller`

Responsibility:

- Custom Nav2 `nav2_core::Controller` plugin named `next_nav2_controller::NextNav2Controller`.
- Supports `rollout`, `rpp`, and `mpc` modes, though current `nav2_params.yaml` uses `rpp`.

Risk level:

- High. It owns low-level tracking behavior and dynamic speed/intent behavior inside Nav2.

### 4.7 `next2_shelf_simple`

Responsibility:

- Shelf detection from reflector hotspots.
- Geometric refinement and validation.
- Shelf docking math helpers.
- Deprecated direct inserter node.

Risk level:

- High for docking behavior, medium otherwise.

### 4.8 `map_editor`

Responsibility:

- Standalone Flask map editor package.

Developer note:

- This package has `src/map_editor/COLCON_IGNORE`.
- It appears to be legacy or alternate tooling, not the main integrated editor path.
- `map_editor_server.py` now resolves its map from a parameter, environment override, active-map config, or bringup default map.

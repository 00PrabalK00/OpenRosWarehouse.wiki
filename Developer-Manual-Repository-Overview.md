# Developer Manual: Repository Overview

Part of the [Developers Guide](Developers-Guide).

## 1. Purpose Of This Manual

This manual is for developers maintaining the `OpenRosWarehouse` repository, not robot operators. It explains what is in the codebase, how the runtime is assembled, where state lives, what each package owns, how data moves through the system, and where changes are risky.

This repository is a ROS 2 warehouse robot stack with these major traits:

- A ROS 2 control plane built from custom Python nodes plus one custom Nav2 controller plugin (C++).
- A Flask web application that embeds a ROS 2 node (`RosBridge`) and exposes 148 HTTP endpoints.
- A SQLite-backed persistence model for zones, paths, layouts, UI mappings, robot profiles, mission state, recognition templates, action-point configuration, and users.
- A stack launcher pattern where the management plane comes up first and `stack_manager` launches Nav2 or SLAM as subprocesses later.
- A dual-LiDAR safety and relocalization pipeline.
- A shelf-docking pipeline built on zone semantics, detector/refiner outputs, and a local insertion controller.

Where behavior is unclear or inconsistent, this document says so explicitly.

---

## 2. Full Source Tree

```
/home/next/testBuild/                  ← colcon workspace root
├── src/
│   ├── ui_ws/                         ← package: ugv_bringup (ament_cmake)
│   │   ├── launch/
│   │   │   ├── zone_nav_ui.launch.py  ← MAIN entry point
│   │   │   ├── navigation.launch.py
│   │   │   ├── slam.launch.py
│   │   │   ├── nav2_bringup_wrapper.launch.py
│   │   │   ├── online_async_launch.py
│   │   │   └── ... (camera, joystick, localization, safety, mode_switcher, rsp, waypoints_follow)
│   │   ├── config/
│   │   │   ├── robot.yaml             ← master tunable config for all nodes
│   │   │   ├── twist_mux.yaml         ← velocity priority config (separate from robot.yaml)
│   │   │   ├── nav2_params.yaml       ← Nav2 + RPP controller params
│   │   │   ├── active_map_config.yaml ← active map selection (runtime-written)
│   │   │   ├── path_metadata.yaml     ← path-mode graph metadata and loop settings
│   │   │   ├── robot_profiles/        ← robot profile YAML mirrors + registry
│   │   │   │   ├── registry.yaml
│   │   │   │   ├── ugv-01.yaml
│   │   │   │   └── artifacts/ugv-01/  ← URDF and version artifacts
│   │   │   └── robot_runtime_config/  ← deployment snapshots, active runtime config
│   │   ├── maps/                      ← PGM map files and YAML descriptors
│   │   └── urdf/                      ← robot.urdf.xacro + component xacros
│   │
│   ├── next_ros2ws_core/              ← package: next_ros2ws_core (ament_python)
│   │   └── src/
│   │       ├── zone_manager.py        ← zones, paths, layouts, shelf handoff
│   │       ├── navigation_arbitrator.py ← serializes public navigation ingress
│   │       ├── control_mode_manager.py  ← canonical /control_mode topic
│   │       ├── mission_manager.py     ← mission sequencing state
│   │       ├── safety_controller.py   ← obstacle detection, E-stop, velocity gate
│   │       ├── map_manager.py         ← active map selection and upload
│   │       ├── map_layer_manager.py   ← editable keepout/slow/restricted layers
│   │       ├── map_editor_manager.py  ← integrated map editor staging
│   │       ├── settings_manager.py    ← UI mappings persistence
│   │       ├── stack_manager.py       ← starts/stops Nav2 or SLAM subprocesses
│   │       ├── keepout_zone_publisher.py ← publishes Nav2 costmap filter masks
│   │       ├── mode_switcher.py       ← applies twist_mux locks from control mode
│   │       ├── db_manager.py          ← thread-safe SQLite access (DatabaseManager)
│   │       ├── topic_catalog.py       ← canonical topic/service name registry
│   │       ├── action_registry.py     ← action point type registry
│   │       ├── map_dotted_truth.py    ← dotted-map rendering (main thread)
│   │       ├── map_dotted_truth_worker.py ← dotted-map rendering (worker)
│   │       ├── docking_contracts.py   ← docking state contracts
│   │       ├── docking_gate.py        ← docking gate logic
│   │       ├── docking_insertion_controller.py ← local docking controller
│   │       ├── docking_motion_gate.py ← motion gate for docking
│   │       └── docking_supervisor.py  ← docking workflow supervisor
│   │
│   ├── next_ros2ws_web/               ← package: next_ros2ws_web (ament_python)
│   │   ├── src/
│   │   │   ├── zone_web_ui.py         ← Flask app + 148 HTTP endpoints + app.run
│   │   │   ├── ros_bridge.py          ← RosBridge ROS2 node (in-process with Flask)
│   │   │   ├── next_ops.py            ← role/permission model, user management, event log
│   │   │   ├── zone_ops.py            ← zone HTTP operation helpers
│   │   │   ├── mode_ops.py            ← mode/stack HTTP operation helpers
│   │   │   ├── safety_ops.py          ← safety HTTP operation helpers
│   │   │   └── dotted_map.py          ← dotted-map generation (web layer copy)
│   │   └── web/
│   │       ├── templates/             ← Jinja2 HTML templates (index, map_editor, device_config, ...)
│   │       └── static/                ← JavaScript, CSS, static assets
│   │
│   ├── next_ros2ws_tools/             ← package: next_ros2ws_tools (ament_python)
│   │   └── src/
│   │       ├── scan_merger.py         ← dual-LiDAR union scan and cloud
│   │       ├── auto_reloc.py          ← correlative relocalization helper
│   │       ├── db_viewer.py           ← optional HTTP SQLite viewer
│   │       ├── odom_tf_bridge.py      ← odometry to TF publisher
│   │       ├── slam_scan_gate.py      ← gates scan topic for SLAM
│   │       └── tf_topic_relay.py      ← TF topic relay utility
│   │
│   ├── next_ros2ws_interfaces/        ← package: next_ros2ws_interfaces (ament_cmake)
│   │   ├── msg/                       ← Zone.msg, Path.msg, Layout.msg, MotionIntentStatus.msg
│   │   ├── srv/                       ← 38 service definitions
│   │   └── action/                    ← GoToZone.action, FollowPath.action
│   │
│   ├── next2_shelf_simple/            ← package: next2_shelf_simple (ament_python)
│   │   └── next2_shelf_simple/
│   │       ├── shelf_detector.py      ← intensity-based reflector detection
│   │       ├── shelf_geometric_refiner.py ← pose NLS refinement and validation
│   │       ├── shelf_docking.py       ← docking geometry helpers
│   │       └── shelf_inserter.py      ← deprecated inserter
│   │
│   ├── next_nav2_controller/          ← package: next_nav2_controller (ament_cmake, C++)
│   │   ├── src/                       ← custom Nav2 controller plugin source
│   │   └── plugin_description.xml     ← pluginlib registration
│   │
│   └── map_editor/                    ← package: map_editor (ament_python, COLCON_IGNORE'd)
│       └── src/
│           └── map_editor_server.py   ← standalone legacy map editor server
│
├── wiki/                              ← GitHub wiki clone (this documentation)
├── build/, install/, log/             ← colcon artifacts — never treat as source
└── scripts/                           ← utility and harness scripts
```

---

## 3. Package Dependency Graph

```mermaid
graph TD
    IF[next_ros2ws_interfaces]
    CORE[next_ros2ws_core]
    WEB[next_ros2ws_web]
    TOOLS[next_ros2ws_tools]
    SHELF[next2_shelf_simple]
    CTRL[next_nav2_controller]
    BRINGUP[ugv_bringup / ui_ws]

    subgraph External
        ROS2[rclpy / std_msgs / geometry_msgs / sensor_msgs / nav_msgs]
        NAV2[nav2_msgs / lifecycle_msgs / visualization_msgs]
        TF[tf2_ros / tf2_geometry_msgs]
        FLASK[Flask / flask_cors]
        CV[opencv / PIL / numpy / psutil]
        YAML_PKG[PyYAML]
        SQLITE[sqlite3 stdlib]
        ROSBRIDGE[rosbridge_server]
        TWISTMUX[twist_mux]
        NAV2STACK[Nav2 full stack]
        SLAM[slam_toolbox]
    end

    IF --> CORE
    IF --> WEB
    CORE --> WEB
    TOOLS --> WEB
    SHELF --> CORE
    ROS2 --> CORE
    ROS2 --> WEB
    ROS2 --> TOOLS
    ROS2 --> PGV
    ROS2 --> SHELF
    NAV2 --> CORE
    NAV2 --> PGV
    TF --> CORE
    TF --> TOOLS
    TF --> SHELF
    TF --> PGV
    FLASK --> WEB
    CV --> WEB
    CV --> TOOLS
    SQLITE --> CORE
    YAML_PKG --> CORE
    BRINGUP --> CORE
    BRINGUP --> WEB
    BRINGUP --> TOOLS
    BRINGUP --> SHELF
    BRINGUP --> CTRL
    BRINGUP --> ROSBRIDGE
    BRINGUP --> TWISTMUX
    BRINGUP --> NAV2STACK
    BRINGUP --> SLAM
```

---

## 4. Database Schema

All structured state is stored in `~/DB/robot_data.db` (path configurable via `db_path` launch arg). The database is created and migrated by `DatabaseManager` in `src/next_ros2ws_core/src/db_manager.py`.

### 4.1 Entity-Relationship Diagram

```mermaid
erDiagram
    zones {
        TEXT id PK
        TEXT name UK
        REAL position_x
        REAL position_y
        REAL position_z
        REAL orientation_x
        REAL orientation_y
        REAL orientation_z
        REAL orientation_w
        TEXT frame_id
        TEXT type
        REAL speed
        TEXT action
        REAL charge_duration
        INTEGER zone_order
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    paths {
        TEXT id PK
        TEXT name UK
        TEXT frame_id
        TEXT points
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    layouts {
        TEXT id PK
        TEXT name UK
        TEXT description
        TEXT map_path
        TEXT zones
        TEXT paths
        TEXT filters
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    ui_mappings {
        TEXT category PK
        TEXT key PK
        TEXT value
        TIMESTAMP updated_at
    }

    mission_state {
        INTEGER id PK
        TEXT current_zone
        TEXT data
        TEXT interrupted_by
        TEXT message
        INTEGER pending_resume
        INTEGER progress
        INTEGER running
        TEXT type
        REAL updated_at
    }

    map_layers {
        INTEGER id PK
        TEXT no_go_zones
        TEXT restricted
        TEXT slow_zones
        TIMESTAMP updated_at
    }

    robot_profiles {
        TEXT robot_id PK
        TEXT payload
        INTEGER profile_version
        INTEGER schema_version
        TIMESTAMP updated_at
    }

    robot_profile_registry {
        INTEGER id PK
        TEXT active_robot_id
        TIMESTAMP updated_at
    }

    recognition_templates {
        TEXT template_id PK
        TEXT family_key
        TEXT name
        TEXT category
        TEXT geometry_type
        INTEGER version
        TEXT status
        TEXT parent_template_id
        TEXT payload
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    action_point_configs {
        TEXT zone_name PK
        TEXT point_type
        TEXT template_id
        TEXT action_id
        INTEGER recognize
        TEXT payload
        TIMESTAMP updated_at
    }

    users {
        TEXT username PK
        TEXT role
        TEXT password_hash
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    schema_meta {
        TEXT key PK
        TEXT value
    }

    zones ||--o{ action_point_configs : "zone_name references zone name"
    action_point_configs }o--o| recognition_templates : "template_id"
    robot_profile_registry ||--o| robot_profiles : "active_robot_id"
```

### 4.2 Table Descriptions

| Table | Owner | Purpose |
|---|---|---|
| `zones` | `DatabaseManager` / `zone_manager` | Named robot stops with pose, type, speed, action, and ordering |
| `paths` | `DatabaseManager` / `zone_manager` | Named sequences of points with frame and serialized waypoint list |
| `layouts` | `DatabaseManager` / `zone_manager` | Saved configurations grouping zones, paths, and filter settings |
| `ui_mappings` | `settings_manager` / `RosBridge` | Key-value UI configuration by category (topic overrides, toggles) |
| `mission_state` | `mission_manager` | Single-row persistent mission progress state |
| `map_layers` | `map_layer_manager` | Single-row serialized JSON for no-go, restricted, and slow zones |
| `robot_profiles` | `RosBridge` | Full robot profile payloads keyed by robot ID |
| `robot_profile_registry` | `RosBridge` | Single-row active robot ID pointer |
| `recognition_templates` | `RosBridge` | Shelf/target recognition template assets with versioning |
| `action_point_configs` | `RosBridge` / `zone_manager` | Per-zone action point metadata linking zones to templates |
| `users` | `next_ops.py` / `DatabaseManager` | Username, role, and SHA-256 password hash |
| `schema_meta` | `DatabaseManager` | Schema version tracking for migrations |

---

## 5. Config Files Reference

### 5.1 `src/ui_ws/config/robot.yaml`

The master operator-facing configuration file. Every node that reads `robot.yaml` loads the entire file — each node ignores sections that do not belong to it. Top-level keys match ROS2 node names.

Sections present (verified from file):

| Section key | Consumed by |
|---|---|
| `scan_merger` | `scan_merger` node — LiDAR merge parameters |
| `safety_controller` | `safety_controller` node — obstacle detection thresholds |
| `zone_manager` | `zone_manager` node — zone arrival footprint, shelf handoff params |
| `stack_manager` | `stack_manager` node — default startup mode |
| `shelf_detector` | `shelf_detector` node |
| `shelf_geometric_refiner` | `shelf_geometric_refiner` node |
| `keepout_zone_publisher` | `keepout_zone_publisher` node |

Key parameter (verified): `zone_arrival_footprint_polygon: '[[0.40, 0.37], [0.40, -0.37], [-0.40, -0.37], [-0.40, 0.37]]'`  
This defines the collision footprint (0.40 m front/rear, 0.37 m side) used to detect zone arrival — not just point-distance.

Note: Nav2 controller (RPP) parameters live in `config/nav2_params.yaml`, not `robot.yaml`.

### 5.2 `src/ui_ws/config/twist_mux.yaml`

Velocity priority configuration for `twist_mux`. Kept separate from `robot.yaml` because combining them caused a priority mismatch that blocked `cmd_vel` in autonomous mode. Do not merge these files.

### 5.3 `src/ui_ws/config/active_map_config.yaml`

Runtime-written by `map_manager`. Contains one key: `active_map: <filename>.yaml`. Example:

```yaml
active_map: NextFactory.yaml
```

### 5.4 `src/ui_ws/config/path_metadata.yaml`

Written and read by `RosBridge`. Contains named path definitions with waypoints (zone names and coordinates) and settings (loop type, loop mode, direction, curved segments). This is the legacy/mirror format — the primary store is the `paths` table in SQLite.

### 5.5 `src/ui_ws/config/robot_profiles/registry.yaml`

Active robot registry. Contains:

```yaml
schema_version: 1
active_robot_id: UGV-01
updated_at: <unix timestamp>
```

### 5.6 `src/ui_ws/config/robot_profiles/<robot_id>.yaml`

Per-robot profile YAML mirrors. These are exported copies of the database `robot_profiles` table payload. The primary store is the DB — YAML files are mirrors for human inspection and legacy import. Profile fields include: `robot_id`, `namespace`, `base_frame`, `sensor_frames`, `urdf_source`, `nav2_params_file`, `map_association`, `ui_toggles`, `mappings`.

### 5.7 `src/ui_ws/config/robot_runtime_config/`

Contains `active/` and `snapshots/` subdirectories with deployment state. Written by `RosBridge` during robot profile deployment.

---

## 6. External Dependencies And Their Roles

| Dependency | Install | Role In System |
|---|---|---|
| **ROS 2 Humble** | Platform | All nodes, topics, services, actions, TF, lifecycle |
| **Nav2** | `ros-humble-navigation2` `ros-humble-nav2-bringup` | Path planning, obstacle avoidance, AMCL localization. Spawned by `stack_manager` as subprocess |
| **slam_toolbox** | `ros-humble-slam-toolbox` | Online async SLAM for map building. Spawned by `stack_manager` as subprocess |
| **rosbridge_suite** | `ros-humble-rosbridge-suite` | WebSocket bridge at port 9090 for browser ROSLIB.js clients. Runs as `rosbridge_websocket` node |
| **twist_mux** | `ros-humble-twist-mux` | Velocity source priority mux. Hard production dependency — missing it aborts launch at `generate_launch_description()` time. Config in `twist_mux.yaml` |
| **Flask** | `python3-flask` | HTTP web server for operator UI at port 5000. Runs threaded inside `zone_web_ui.py` |
| **flask-cors** | `python3-flask-cors` | CORS restriction to `localhost:5000` and `127.0.0.1:5000` only |
| **OpenCV** | `python3-opencv` | Map image processing, scan overlay rendering |
| **Pillow** | `python3-pil` | PGM/PNG map image loading and manipulation |
| **numpy** | `python3-numpy` | Scan processing, geometry calculations |
| **psutil** | `python3-psutil` | Process health monitoring in `stack_manager` |
| **xacro** | `ros-humble-xacro` | URDF/Xacro processing for robot description |

---

## 7. Ownership Model Summary

### Control Ownership

- `control_mode_manager` — owns `/control_mode` topic (TRANSIENT_LOCAL QoS — latecomers see current state immediately)
- `mode_switcher` — converts control mode into `twist_mux` lock/unlock calls
- `twist_mux` — selects one velocity source based on priority config
- `safety_controller` — **sole writer** to the final wheel command topic; all velocity passes through here
- `navigation_arbitrator` — **sole public navigation ingress**; serializes all public goal requests to prevent races
- `zone_manager` — owns zone/path/layout semantics and private navigation actions; calls `SetMotionIntent` service on custom Nav2 controller (low-latency, not via Nav2 actions directly)
- `mission_manager` — owns mission sequencing state
- `stack_manager` — owns Nav2/SLAM subprocess lifecycle

### Data Ownership

- `DatabaseManager` (`db_manager.py`) — primary persistent store `~/DB/robot_data.db`
- `map_manager` — `active_map_config.yaml` and canonical maps directory resolution
- `map_layer_manager` — editable filter layer objects in `map_layers` DB table
- `map_editor_manager` — editor staging files (`.map_editor_stage.png`, `.map_editor_stage.yaml`)
- `settings_manager` — UI mappings persistence in `ui_mappings` DB table
- `RosBridge` — robot profile storage, deployment snapshots, recognition templates, many UI-facing cached views

---

## 8. Access Control Model

The web layer uses five roles with permission-based access control (defined in `next_ops.py`):

| Role | UI Access | Permissions |
|---|---|---|
| `viewer` | `/user` | `model:read`, `validation:read`, `events:read`, `network:read` |
| `editor` | `/editor` | viewer permissions + `model:write`, `validation:run` |
| `engineer` | `/dev` | editor permissions + `generated:read`, `import:run`, `export:run`, `events:write` |
| `admin` | `/dev` | engineer permissions + `deploy:push`, `deploy:rollback`, `admin:users`, `db:download`, `test_mode:run` |
| `service` | `/dev` | engineer permissions + `schema:migrate`, `test_mode:run`, `db:download` |

Default credentials on first launch: **admin / admin** (created automatically if no users exist).

Motion-critical endpoints (17 paths in `_MOTION_PATHS`) require an authenticated session or `X-API-Token` header:

```
/api/manual/velocity      /api/estop/activate     /api/estop/reset
/api/mode/manual          /api/mode/auto           /api/zones/goto
/api/path_mode/goto       /api/path/follow         /api/path/stop
/api/sequence/start       /api/sequence/stop       /api/safety/force_resume
/api/safety/override      /api/robot/set_pose      /api/stack/mode
/api/stack/shutdown       /api/auto_relocate       /api/mission/resume
/api/mission/clear
```

---

## 9. Workspace Model

The canonical colcon workspace root is the repository root, not `src/ui_ws`.

Important workspace details:

- `src/ui_ws` is a real package named `ugv_bringup`.
- `src/ui_ws/src/` is a nested mirror workspace, not the primary source of truth.
- `src/ui_ws/scripts/sync_workspace_mirror.py` keeps `src/ui_ws/src/<pkg>` symlinked to top-level `src/<pkg>`.
- `src/ui_ws/src/COLCON_IGNORE` prevents duplicate package discovery when building from the repo root.
- `map_editor` package has a `COLCON_IGNORE` file at its root — it is excluded from normal builds.

Build command (from workspace root):

```bash
colcon build --symlink-install
source install/local_setup.bash
```

---

## 10. Topic And Service Name Catalog

The canonical source of truth for all topic and service names is `src/next_ros2ws_core/src/topic_catalog.py` (`DEFAULT_TOPICS` dict). Key entries:

| Key | Default Name |
|---|---|
| `service_save_zone` | `/save_zone` |
| `service_get_zones` | `/get_zones` |
| `service_set_control_mode` | `/set_control_mode` |
| `service_safety_emergency_stop` | `safety/emergency_stop` |
| `service_stack_set_mode` | `/stack/set_mode` |
| `service_mission_start_sequence` | `/mission/start_sequence` |
| `service_arbitrator_request_goal` | `/arbitrator/request_goal` |
| `publisher_cmd_vel_manual` | `/cmd_vel_joy` |
| `subscription_control_mode` | `/control_mode` |
| `subscription_scan_overlay_primary` | `/scan_combined_cloud` |
| `ui_speed_fallback_wheel_cmd_vel` | `/wheel_controller/cmd_vel_unstamped` |

Shelf status topics (verified from launch file comments):
- `shelf_detector` publishes to `/shelf/status_json` as `std_msgs/String` (JSON)
- `shelf_geometric_refiner` reads `/shelf/status_json` and publishes `/shelf/refined_status_json`
- `zone_manager` reads `/shelf/refined_status_json`

Using `std_msgs/String` for shelf status decouples shelf detection from the custom message definitions.
| `/cmd_vel_joy` |
| `subscription_control_mode` | `/control_mode` |
| `subscription_scan_overlay_primary` | `/scan_combined_cloud` |
| `ui_speed_fallback_wheel_cmd_vel` | `/wheel_controller/cmd_vel_unstamped` |

Shelf status topics (verified from launch file comments):
- `shelf_detector` publishes to `/shelf/status_json` as `std_msgs/String` (JSON)
- `shelf_geometric_refiner` reads `/shelf/status_json` and publishes `/shelf/refined_status_json`
- `zone_manager` reads `/shelf/refined_status_json`

Using `std_msgs/String` for shelf status decouples shelf detection from the custom message definitions.

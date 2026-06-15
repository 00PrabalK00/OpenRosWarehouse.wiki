# Developer Manual: Runtime And Launch

Part of the [Developers Guide](Developers-Guide).

---

## 1. Prerequisites

### 1.1 ROS 2 Distribution

This workspace targets **ROS 2 Humble Hawksbill** on Ubuntu 22.04.

```bash
source /opt/ros/humble/setup.bash
```

### 1.2 Required External Packages

Install via apt before building:

```bash
sudo apt install \
  ros-humble-rosbridge-suite \
  ros-humble-twist-mux \
  ros-humble-nav2-bringup \
  ros-humble-slam-toolbox \
  ros-humble-robot-state-publisher \
  ros-humble-joint-state-publisher \
  ros-humble-gazebo-ros-pkgs \
  ros-humble-tf2-tools \
  ros-humble-v4l2-camera
```

`twist_mux` is a **hard launch-time dependency**: the launch file calls `get_package_share_directory('twist_mux')` at `generate_launch_description()` time and will abort immediately if it is missing.

### 1.3 Python Dependencies

```bash
pip3 install flask flask-cors opencv-python pillow pyyaml
```

### 1.4 Workspace Dependencies (rosdep)

```bash
cd /home/next/testBuild
rosdep install --from-paths src --ignore-src -r -y
```

---

## 2. Build Instructions

### 2.1 Full Workspace Build

Always run from the workspace root:

```bash
cd /home/next/testBuild
colcon build --symlink-install
source install/local_setup.bash
```

`--symlink-install` is required. Python source files are symlinked from `src/` into the install tree; without this flag every Python edit requires a rebuild.

### 2.2 Selective Rebuild (Faster During Development)

Rebuild only the packages you changed:

```bash
colcon build --symlink-install --packages-select next_ros2ws_core next_ros2ws_web
```

Or for the custom Nav2 controller:

```bash
colcon build --symlink-install --packages-select next_nav2_controller
```

### 2.3 Interface Package — Must Rebuild First

If you change any `.msg`, `.srv`, or `.action` file in `next_ros2ws_interfaces`, you **must** rebuild interfaces before rebuilding dependent packages:

```bash
colcon build --symlink-install --packages-select next_ros2ws_interfaces
source install/local_setup.bash
colcon build --symlink-install
```

Skipping this leaves stale generated Python stubs and produces cryptic import errors.

### 2.4 Clean Environment Launch

The repository provides `test.sh`, which strips stale overlay prefixes before sourcing and launching. Use this instead of a bare `ros2 launch` command when you suspect overlay leakage from another workspace:

```bash
./test.sh
```

Set `NEXT_AUTO_BUILD=1` to trigger an automatic build before launch:

```bash
NEXT_AUTO_BUILD=1 ./test.sh
```

---

## 3. Launch Reference

### 3.1 Main Launch Command

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py
```

Launch file location: `src/ui_ws/launch/zone_nav_ui.launch.py`  
Package name: `ugv_bringup` (the `src/ui_ws/` package)

### 3.2 Launch Arguments

All arguments are optional. Defaults match a development / commissioning scenario where Nav2 is not auto-started and optional subsystems are enabled.

| Argument | Default | Purpose |
|---|---|---|
| `use_sim_time` | `false` | Subscribe to `/clock` instead of wall clock (Gazebo / bag replay) |
| `stack_startup_mode` | `stop` | Auto-start mode on launch: `nav`, `slam`, or `stop` |
| `robot_namespace` | `""` | ROS 2 namespace prefix for core node endpoints (empty = global names) |
| `db_path` | `~/DB/robot_data.db` | SQLite database path shared by all DB-backed nodes |
| `enable_db_viewer` | `false` | Launch the HTTP SQLite browser on `db_viewer_port` |
| `db_viewer_port` | `8000` | HTTP port for the optional DB viewer |
| `enable_auto_reloc` | `true` | Launch the `auto_reloc` correlative relocalization node |
| `enable_shelf_detector` | `true` | Launch `shelf_detector` and `shelf_geometric_refiner` nodes |
| `enable_ui_scan_overlay_processing` | `true` | Enable scan-overlay rendering inside the web UI node |
| `rosbridge_port` | `9090` | WebSocket port for browser ROSLIB clients |

### 3.3 Common Launch Configurations

**Development (core only, no Nav2):**

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py
```

**Production with Nav2 auto-start:**

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py stack_startup_mode:=nav
```

**Mapping (SLAM auto-start):**

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py stack_startup_mode:=slam
```

**Simulation with Nav2:**

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py \
  use_sim_time:=true \
  stack_startup_mode:=nav
```

**Minimal (no optional subsystems, for low-resource debugging):**

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py \
  enable_auto_reloc:=false \
  enable_shelf_detector:=false \
  enable_ui_scan_overlay_processing:=false
```

**With DB viewer:**

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py enable_db_viewer:=true
```

### 3.4 Config Files Loaded at Launch

| File | Consumer | Purpose |
|---|---|---|
| `src/ui_ws/config/robot.yaml` | `zone_manager`, `safety_controller`, `scan_merger`, `stack_manager`, `keepout_zone_publisher`, shelf nodes | Main custom-node parameter bundle |
| `src/ui_ws/config/twist_mux.yaml` | `twist_mux` | Velocity-source priorities and lock topics |
| `src/ui_ws/config/robot_profiles/ugv-01.yaml` | `RosBridge` | Active robot profile mirror |
| `src/ui_ws/config/robot_profiles/registry.yaml` | `RosBridge` | Profile registry mirror |
| `src/ui_ws/config/.map_editor_stage.yaml` | `map_editor_manager` | Internal staging state (not hand-edited) |
| `src/next_ros2ws_tools/config/relocalization_params.yaml` | `auto_reloc` | Relocalization tuning (if found) |

**Important:** `src/ui_ws/config/path_metadata.yaml` is **not** a runtime data source. The system reads zone and path data exclusively from SQLite. Editing that YAML file has no effect on a running system.

---

## 4. Node Startup Sequence

```mermaid
flowchart TD
    A[ros2 launch ugv_bringup zone_nav_ui.launch.py] --> B

    B["Group 1 — Zone & State Ownership\nzone_manager\nnavigation_arbitrator\ncontrol_mode_manager\nmission_manager"]
    B --> C

    C["Group 2 — Safety & Sensors\nsafety_controller\nscan_merger\n[shelf_detector if enabled]\n[shelf_geometric_refiner if enabled]\n[auto_reloc if enabled]"]
    C --> D

    D["Group 3 — Map & Settings\nmap_manager\nmap_layer_manager\nmap_editor_manager\nsettings_manager\nkeeout_zone_publisher"]
    D --> E

    E["Group 4 — Stack & Velocity\nstack_manager\nmode_switcher\ntwist_mux"]
    E --> F

    F["Group 5 — Web Layer\nrosbridge_websocket :9090\nzone_web_ui Flask :5000"]
    F --> G

    G["Group 6 — Optional\n[db_viewer :8000 if enabled]"]
    G --> H

    H["stack_manager executes stack_startup_mode\nstop → idle\nnav  → spawns navigation.launch.py subprocess\nslam → spawns slam.launch.py subprocess"]
```

All nodes in Groups 1–6 are started simultaneously by `LaunchDescription`. The grouping above reflects logical dependencies, not enforced ordering. `stack_manager` takes the `startup_mode` argument and independently triggers the Nav2 or SLAM subprocess after its own initialization.

---

## 5. Node Reference

### 5.1 All Nodes Started by `zone_nav_ui.launch.py`

| Node | Package | Source File | Role |
|---|---|---|---|
| `zone_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/zone_manager.py` | Zone and path CRUD, shelf docking handoff, navigation semantics |
| `navigation_arbitrator` | `next_ros2ws_core` | `src/next_ros2ws_core/src/navigation_arbitrator.py` | Serializes public navigation ingress |
| `control_mode_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/control_mode_manager.py` | Canonical `/control_mode` publisher |
| `mission_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/mission_manager.py` | Zone mission sequencing |
| `pgv_reader` | `next_ros2ws_pgv` | `src/next_ros2ws_pgv/src/pgv_reader.py` | P+F R3138 serial driver |
| `pgv_localizer` | `next_ros2ws_pgv` | `src/next_ros2ws_pgv/src/pgv_localizer.py` | Tag-to-map pose translation |
| `velocity_smoother` | `nav2_velocity_smoother` | — | Acceleration/jerk shaping and speed governor |
| `safety_controller` | `next_ros2ws_core` | `src/next_ros2ws_core/src/safety_controller.py` | Final motion safety gate, E-stop |
| `scan_merger` | `next_ros2ws_tools` | `src/next_ros2ws_tools/src/scan_merger.py` | Dual-LiDAR union scan and point cloud |
| `shelf_detector` | `next2_shelf_simple` | `src/next2_shelf_simple/.../shelf_detector.py` | Reflector intensity shelf detection (optional) |
| `shelf_geometric_refiner` | `next2_shelf_simple` | `src/next2_shelf_simple/.../shelf_geometric_refiner.py` | Shelf pose NLS refinement (optional) |
| `auto_reloc` | `next_ros2ws_tools` | `src/next_ros2ws_tools/src/auto_reloc.py` | Correlative relocalization helper (optional) |
| `map_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/map_manager.py` | Active map load and upload |
| `map_layer_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/map_layer_manager.py` | Editable keepout, slow, and restricted layer objects |
| `map_editor_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/map_editor_manager.py` | Integrated map editor staging |
| `settings_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/settings_manager.py` | UI mapping persistence |
| `keepout_zone_publisher` | `next_ros2ws_core` | `src/next_ros2ws_core/src/keepout_zone_publisher.py` | Nav2 costmap filter mask publisher |
| `stack_manager` | `next_ros2ws_core` | `src/next_ros2ws_core/src/stack_manager.py` | Nav2 and SLAM subprocess owner |
| `mode_switcher` | `next_ros2ws_core` | `src/next_ros2ws_core/src/mode_switcher.py` | Applies `twist_mux` velocity locks |
| `twist_mux` | external (`twist_mux`) | config-driven | Velocity-source priority multiplexer |
| `rosbridge_websocket` | external (`rosbridge_server`) | — | Browser WebSocket bridge (ROSLIB) |
| `zone_web_ui` | `next_ros2ws_web` | `src/next_ros2ws_web/src/zone_web_ui.py` | Flask web UI plus in-process `RosBridge` |
| `db_viewer` | `next_ros2ws_tools` | `src/next_ros2ws_tools/src/db_viewer.py` | HTTP SQLite browser (optional) |

### 5.2 Nav2 / SLAM Nodes (Not Launched Directly)

These are spawned by `stack_manager` as subprocesses, or started manually with separate launch files:

- `map_server`, `amcl`, `lifecycle_manager_localization`
- `planner_server`, `controller_server`, `local_costmap`, `global_costmap`
- `behavior_server`, `bt_navigator`, `lifecycle_manager_navigation`
- `slam_toolbox`

---

## 6. Stack Lifecycle

### 6.1 Modes

| Mode | Behavior |
|---|---|
| `stop` | Core management nodes only. Nav2 and SLAM are not running. Robot cannot navigate autonomously. |
| `nav` | `stack_manager` spawns `navigation.launch.py` as a subprocess. AMCL + Nav2 become active. |
| `slam` | `stack_manager` spawns `slam.launch.py` as a subprocess. `slam_toolbox` active; use for map building. |

### 6.2 Switching Modes at Runtime

Via the web API:

```bash
curl -X POST http://localhost:5000/api/stack/mode \
  -H "Content-Type: application/json" \
  -d '{"mode": "nav"}'
```

Via the web UI: **Dev workspace → Stack panel → Nav / SLAM / Stop buttons**

Via ROS service:

```bash
ros2 service call /stack/set_mode std_srvs/srv/SetBool "{data: true}"
```

Services exposed by `stack_manager`:

- `/stack/set_mode` — change mode
- `/stack/status` — current mode and health
- `/stack/shutdown` — stop current stack process

### 6.3 Subprocess Logs

`stack_manager` writes Nav2 and SLAM subprocess output to:

```
{repo_dir}/log/stack_manager/nav_<timestamp>.log
{repo_dir}/log/stack_manager/slam_<timestamp>.log
```

An owner lock file at `{log_dir}/owner.lock` (PID-based) prevents two `stack_manager` instances from controlling the same subprocess.

---

## 7. Web UI Access

### 7.1 URLs After Launch

| URL | Purpose | Minimum Role |
|---|---|---|
| `http://localhost:5000` | Main operator UI (home, map, zones, paths) | viewer (any session) |
| `http://localhost:5000/editor` | Map editor workspace | editor |
| `http://localhost:5000/device-config` | Device configuration panel | editor |
| `http://localhost:5000/dev` | Developer/admin workspace | admin |
| `http://localhost:5000/dev/camera` | Live camera feed | admin |
| `ws://localhost:9090` | ROS Bridge WebSocket for ROSLIB | — |
| `http://localhost:8000` | DB viewer (only if `enable_db_viewer:=true`) | — |

### 7.2 Role-Based Access Matrix

| Role | Permissions |
|---|---|
| `viewer` | `model:read`, `validation:read`, `events:read`, `network:read` |
| `editor` | viewer + `model:write`, `validation:run`, `import:run`, `export:run` |
| `engineer` | editor + `generated:read`, `events:write` |
| `admin` | engineer + `deploy:push`, `deploy:rollback`, `test_mode:run`, `admin:users`, `db:download` |
| `service` | admin capabilities except `admin:users`; adds `schema:migrate` |

### 7.3 Authentication

The system supports four authentication mechanisms, checked in this order:

1. **Flask session cookie** — set after `POST /api/next/login`. Signed with `NEXT_WEB_UI_SESSION_SECRET`.
2. **X-API-Token header** — matches the dev panel password (set via `NEXT_DEV_UI_PASSWORD` env var or operator access file).
3. **X-NEXT-USER / X-NEXT-ROLE headers** — role override requiring a valid user in the database.
4. **NEXT_WEB_UI_ROLE environment variable** — fallback role for environments without a session.

**Default credentials (first boot):** `admin` / `admin`  
Password is stored as SHA-256 (unsalted). **Change this immediately on any deployment.**

### 7.4 Motion-Critical Endpoint Protection

The following endpoints require either an active authenticated session or a valid `X-API-Token` header. If no dev panel password is configured, protection is disabled (development convenience only):

```
/api/manual/velocity      /api/estop/activate       /api/estop/reset
/api/mode/manual          /api/mode/auto             /api/zones/goto
/api/path_mode/goto       /api/path/follow           /api/path/stop
/api/sequence/start       /api/sequence/stop         /api/safety/force_resume
/api/safety/override      /api/robot/set_pose        /api/stack/mode
/api/stack/shutdown       /api/auto_relocate         /api/mission/resume
/api/mission/clear
```

---

## 8. Key API Endpoints

### 8.1 Auth

| Method | Path | Body / Notes |
|---|---|---|
| POST | `/api/next/login` | `{username, password}` → sets session |
| GET | `/api/next/session` | Returns current role and username |
| POST | `/api/next/logout` | Clears session |
| GET | `/api/next/permissions` | Returns role permission list |
| GET | `/api/next/users` | Admin only: user list |

### 8.2 Navigation

| Method | Path | Body |
|---|---|---|
| POST | `/api/zones/goto` | `{zone_name}` — triggers GoToZone action |
| POST | `/api/path/follow` | `{path_name}` — triggers FollowPath action |
| POST | `/api/sequence/start` | `{zones: [...]}` — starts mission sequence |
| POST | `/api/sequence/stop` | Cancels active sequence |
| GET | `/api/mission/status` | Mission state JSON |
| POST | `/api/mission/resume` | Resumes paused mission |
| POST | `/api/mission/clear` | Clears mission state |

### 8.3 Stack Control

| Method | Path | Body |
|---|---|---|
| POST | `/api/stack/mode` | `{mode: "nav"\|"slam"\|"stop"}` |
| GET | `/api/stack/status` | Stack health JSON |
| POST | `/api/estop/activate` | Triggers E-STOP |
| POST | `/api/estop/reset` | Resets E-STOP |

### 8.4 Map

| Method | Path | Notes |
|---|---|---|
| GET | `/api/map` | Current occupancy grid; `?dotted=true` for overlay |
| POST | `/api/map/upload` | Upload PGM + YAML |
| POST | `/api/map/set_active` | Switch active map |
| POST | `/api/slam/save_map` | Save SLAM map (slam mode only) |

### 8.5 Zones and Paths

| Method | Path | Notes |
|---|---|---|
| GET | `/api/zones` | Zone list JSON |
| POST | `/api/zones/save` | Create or update zone |
| GET | `/api/paths` | Path list |
| POST | `/api/path/save` | Save trajectory |

### 8.6 Settings and Profiles

| Method | Path | Notes |
|---|---|---|
| GET | `/api/settings/robot_profiles` | Profile list |
| POST | `/api/settings/robot_profiles/select` | `{robot_id}` |
| POST | `/api/settings/robot_profiles/robot_editor/save` | Save profile |
| GET | `/api/settings/robot_profiles/nav2_parameters` | Nav2 tuning params |
| POST | `/api/settings/robot_profiles/nav2_parameters/apply` | Apply params (engineer+ role required) |

---

## 9. Post-Launch Verification

Run these commands after launch to confirm all nodes are healthy:

```bash
# All nodes visible
ros2 node list

# Core topics publishing
ros2 topic echo /control_mode --once
ros2 topic echo /safety/obstacle_stop_active --once

# Stack status
ros2 service call /stack/status std_srvs/srv/Trigger "{}"

# Safety status
ros2 service call /safety/status std_srvs/srv/Trigger "{}"

# Navigation actions registered
ros2 action info /go_to_zone
ros2 action info /zone_follow_path

# TF tree (expect map -> odom -> base_footprint)
ros2 run tf2_ros tf2_echo map base_footprint
ros2 run tf2_tools view_frames

# Nav2 lifecycle (only in nav mode)
ros2 lifecycle get /bt_navigator
ros2 param dump /controller_server

# Database tables present
sqlite3 ~/DB/robot_data.db '.tables'

# Web UI accessible
curl -s http://localhost:5000/api/next/session | python3 -m json.tool
```

---

## 10. Simulation Mode

### 10.1 Prerequisites

```bash
sudo apt install ros-humble-gazebo-ros-pkgs ros-humble-ros2-control \
  ros-humble-ros2-controllers ros-humble-gazebo-ros2-control
```

### 10.2 Launch Simulation Stack

```bash
ros2 launch ugv_bringup launch_sim.launch.py use_sim_time:=true
```

This composes:
- `rsp.launch.py` with `sim_mode:=true` — robot state publisher using Gazebo xacro path
- `joystick.launch.py` — `joy_node` + `teleop_twist_joy` remapped to `/cmd_vel_joy`
- `twist_mux` with `use_sim_time:=true`
- `safety_controller` with `use_sim_time:=true`
- `gazebo_ros/gazebo.launch.py` — loads `src/ui_ws/worlds/small_warehouse.world`
- `spawn_entity.py` — spawns URDF into Gazebo
- Controller spawners for `joint_broad` and `diff_cont`

### 10.3 Launch Management Plane Against Simulation

In a second terminal:

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py \
  use_sim_time:=true \
  stack_startup_mode:=nav
```

### 10.4 Notes on Simulation World

`src/ui_ws/worlds/small_warehouse.world` exists in the repository but is intentionally minimal (ground plane, sun, basic physics). It may not match production simulation needs. Extend it in-place rather than creating a new world file.

---

## 11. Runtime Communication Architecture

```mermaid
flowchart TB
    Browser[Browser / ROSLIB]
    Flask[zone_web_ui.py\nFlask :5000]
    RB[RosBridge\nin-process object]
    RBWS[rosbridge_websocket\n:9090]
    NAVARB[navigation_arbitrator]
    ZM[zone_manager]
    MM[mission_manager]
    SAFETY[safety_controller]
    MUX[twist_mux]
    NAV2[Nav2 action servers]
    DB[(robot_data.db)]
    KOP[keepout_zone_publisher]
    STACK[stack_manager]

    Browser --> Flask
    Browser --> RBWS
    Flask --> RB
    RB --> NAVARB
    RB --> MM
    RB --> ZM
    RB --> SAFETY
    RB --> KOP
    RB --> STACK
    ZM --> NAV2
    NAVARB --> ZM
    MM --> NAVARB
    NAV2 --> MUX
    RB --> MUX
    MUX --> SAFETY
    SAFETY --> KOP
    ZM <--> DB
    MM <--> DB
    RB <--> DB
```

Key architectural points:
- `RosBridge` is a large in-process ROS 2 node inside `zone_web_ui`, not the external `rosbridge_websocket` package.
- All Flask HTTP routes call into `RosBridge` methods; they do not call ROS services directly.
- `twist_mux` resolves velocity priorities to `/cmd_vel_mux_out`; `safety_controller` reads from that topic to produce the final wheel command.
- The browser uses `rosbridge_websocket` (port 9090) for real-time topic subscriptions via ROSLIB.

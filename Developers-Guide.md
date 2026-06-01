# Developers Guide

This page is the entry point for the developer documentation for `OpenRosWarehouse`.

The manual is split across linked pages so future maintainers can move through the system by concern instead of scrolling one oversized page.

---

## Prerequisites

| Requirement | Version / Notes |
|---|---|
| ROS 2 | Humble (required — all packages declare Humble-compatible deps) |
| Python | 3.10+ (ROS 2 Humble default) |
| SQLite | 3.x (stdlib `sqlite3` module, no separate install needed) |
| `rosbridge_suite` | `sudo apt install ros-humble-rosbridge-suite` |
| `twist_mux` | `sudo apt install ros-humble-twist-mux` (hard production dep — missing it aborts launch) |
| Flask + extensions | `python3-flask`, `python3-flask-cors` (declared in `next_ros2ws_web/package.xml`) |
| Python imaging | `python3-pil`, `python3-opencv`, `python3-numpy`, `python3-psutil` |
| Nav2 | `sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup` |
| `slam_toolbox` | `sudo apt install ros-humble-slam-toolbox` |
| `xacro` | `sudo apt install ros-humble-xacro` |

---

## How To Build

Build from the repository root (not from `src/ui_ws`):

```bash
cd /home/next/testBuild
colcon build --symlink-install
source install/local_setup.bash
```

Rebuild a single package:

```bash
colcon build --symlink-install --packages-select next_ros2ws_core
colcon build --symlink-install --packages-select next_ros2ws_web
colcon build --symlink-install --packages-select next_nav2_controller
```

Full environment setup (add to shell profile):

```bash
source /opt/ros/humble/setup.bash
source /home/next/testBuild/install/local_setup.bash
```

The repository also includes `test.sh` which explicitly clears overlay variables before launching:

```bash
./test.sh
```

---

## How To Launch

Main system launch (management plane only, Nav2/SLAM stopped):

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py
```

Auto-start Nav2 on launch:

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py stack_startup_mode:=nav
```

Auto-start SLAM on launch:

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py stack_startup_mode:=slam
```

Key launch arguments:

| Argument | Default | Description |
|---|---|---|
| `use_sim_time` | `false` | Use simulation clock |
| `stack_startup_mode` | `stop` | Auto-start mode: `nav`, `slam`, or `stop` |
| `robot_namespace` | `''` | Optional namespace prefix for core endpoints |
| `db_path` | `~/DB/robot_data.db` | SQLite database path |
| `enable_db_viewer` | `false` | Launch DB viewer web UI |
| `db_viewer_port` | `8000` | HTTP port for DB viewer |
| `enable_auto_reloc` | `true` | Launch auto relocalization helper |
| `enable_shelf_detector` | `true` | Launch shelf detection nodes |
| `enable_ui_scan_overlay_processing` | `true` | Enable scan-overlay processing in web UI node |
| `rosbridge_port` | `9090` | WebSocket port for browser ROSLIB clients |

---

## How To Access The Web UI

After launch, the Flask web server listens on port 5000:

```
http://localhost:5000
```

Default credentials on first boot: **admin / admin**

Change credentials immediately in the Settings page after first login.

The rosbridge WebSocket is available at:

```
ws://localhost:9090
```

The optional DB viewer (when `enable_db_viewer:=true`) is at:

```
http://localhost:8000
```

---

## Where Things Live

| Path | Package / Role |
|---|---|
| `src/ui_ws/` | `ugv_bringup` — launch files, URDF, maps, config |
| `src/ui_ws/launch/zone_nav_ui.launch.py` | Main system launch file |
| `src/ui_ws/config/robot.yaml` | Master tunable config for all nodes |
| `src/ui_ws/config/twist_mux.yaml` | Velocity priority config for `twist_mux` |
| `src/ui_ws/config/active_map_config.yaml` | Active map selection (written at runtime) |
| `src/ui_ws/config/path_metadata.yaml` | Path-mode graph metadata and loop settings |
| `src/ui_ws/config/robot_profiles/` | Robot profile YAML mirrors and registry |
| `src/ui_ws/config/robot_runtime_config/` | Deployment snapshots, active runtime config |
| `src/next_ros2ws_core/src/` | 16 core Python nodes + `db_manager.py` |
| `src/next_ros2ws_web/src/` | Flask server (`zone_web_ui.py`), `RosBridge` node, ops modules |
| `src/next_ros2ws_web/web/templates/` | Jinja2 HTML templates |
| `src/next_ros2ws_web/web/static/` | JavaScript, CSS, static assets |
| `src/next_ros2ws_tools/src/` | Utility nodes: `scan_merger.py`, `auto_reloc.py`, `db_viewer.py` |
| `src/next_ros2ws_interfaces/msg/` | Custom ROS2 message definitions |
| `src/next_ros2ws_interfaces/srv/` | Custom ROS2 service definitions |
| `src/next_ros2ws_interfaces/action/` | Custom ROS2 action definitions |
| `src/next2_shelf_simple/next2_shelf_simple/` | Shelf detection and docking nodes |
| `src/next_nav2_controller/src/` | Custom Nav2 controller C++ plugin |
| `src/map_editor/src/` | Standalone map editor (COLCON_IGNORE'd) |
| `~/DB/robot_data.db` | SQLite runtime database (created at first launch) |

---

## Development Workflow

Before making any change:

1. **Read `DEVELOPERS_MANUAL.md`** and the linked Developer Manual wiki pages. The system has non-obvious ownership rules and architectural constraints.
2. **Use GitNexus impact analysis** before editing any symbol. Run `gitnexus_impact({target: "symbolName", direction: "upstream"})` to see the blast radius.
3. **Never ignore HIGH or CRITICAL** impact warnings.
4. **Check `robot.yaml`** before creating new parameters — most tunable values already exist there.
5. **Check the DB schema** (`db_manager.py`) before adding new tables — the schema is versioned.
6. After committing, run `npx gitnexus analyze` to keep the code index fresh.

Key architectural rules that must not be violated:

- All velocity commands must pass through `safety_controller` — never write directly to the wheel driver topic.
- `zone_manager` is the sole owner of zone state — do not read zones from disk in other nodes.
- `navigation_arbitrator` is the sole public navigation ingress — do not call Nav2 actions directly from the web layer.
- `stack_manager` owns Nav2/SLAM subprocess lifecycle — do not launch or kill them from other nodes.
- The Flask server uses **HTTP polling only** — do not add WebSocket events from Flask (rosbridge handles real-time data).

---

## Development Workflow Diagram

```mermaid
flowchart TD
    Start([Start: task or bug])
    Read[Read DEVELOPERS_MANUAL.md\nand relevant wiki sections]
    Explore[Explore codebase\ngitnexus_query for concept\ngitnexus_context for symbol]
    Impact[Run gitnexus_impact\non target symbol]
    Risk{Risk level?}
    WarnHigh[WARN USER\nHIGH or CRITICAL risk\nGet explicit approval]
    Edit[Edit source files\nReuse existing functions\nNo new files unless necessary]
    Build[colcon build --symlink-install\nsource install/local_setup.bash]
    Test[Launch system\nros2 launch ugv_bringup zone_nav_ui.launch.py\nTest in browser at localhost:5000]
    Detect[gitnexus_detect_changes\nVerify only expected symbols changed]
    Commit[git commit]
    Reindex[npx gitnexus analyze\nKeep index fresh]

    Start --> Read
    Read --> Explore
    Explore --> Impact
    Impact --> Risk
    Risk -->|LOW or MEDIUM| Edit
    Risk -->|HIGH or CRITICAL| WarnHigh
    WarnHigh --> Edit
    Edit --> Build
    Build --> Test
    Test --> Detect
    Detect --> Commit
    Commit --> Reindex
```

---

## Reading Map

1. [Developer Manual: Repository Overview](Developer-Manual-Repository-Overview) — source tree, packages, DB schema, config files
2. [Developer Manual: Runtime And Launch](Developer-Manual-Runtime-And-Launch) — node startup order, launch args, communication diagram
3. [Developer Manual: ROS2 Nodes And Interfaces](Developer-Manual-ROS2-Nodes-And-Interfaces) — topics, services, actions for each node
4. [Developer Manual: Subsystems And Algorithms](Developer-Manual-Subsystems-And-Algorithms) — zone arrival, shelf docking, safety, path following
5. [Developer Manual: Build, Test, And Workflow](Developer-Manual-Build-Test-And-Workflow) — build commands, run commands, testing
6. [Developer Manual: Debugging And Safe Modification](Developer-Manual-Debugging-And-Safe-Modification) — safe change guide, debug patterns
7. [Developer Manual: Integration, Risks, And Roadmap](Developer-Manual-Integration-Risks-And-Roadmap) — technical debt, known risks, roadmap

## Suggested Paths

For a new developer:

1. [Repository Overview](Developer-Manual-Repository-Overview)
2. [Runtime And Launch](Developer-Manual-Runtime-And-Launch)
3. [ROS2 Nodes And Interfaces](Developer-Manual-ROS2-Nodes-And-Interfaces)

For navigation, missions, docking, or safety work:

1. [Runtime And Launch](Developer-Manual-Runtime-And-Launch)
2. [ROS2 Nodes And Interfaces](Developer-Manual-ROS2-Nodes-And-Interfaces)
3. [Subsystems And Algorithms](Developer-Manual-Subsystems-And-Algorithms)
4. [Debugging And Safe Modification](Developer-Manual-Debugging-And-Safe-Modification)

For UI or backend work:

1. [Repository Overview](Developer-Manual-Repository-Overview)
2. [ROS2 Nodes And Interfaces](Developer-Manual-ROS2-Nodes-And-Interfaces)
3. [Subsystems And Algorithms](Developer-Manual-Subsystems-And-Algorithms)
4. [Build, Test, And Workflow](Developer-Manual-Build-Test-And-Workflow)

For architecture cleanup or project planning:

1. [Integration, Risks, And Roadmap](Developer-Manual-Integration-Risks-And-Roadmap)
2. Cross-reference the owning packages in [Repository Overview](Developer-Manual-Repository-Overview)

---

## Coverage

The linked pages document:

- Package structure and ownership
- Launch flow and stack management
- Nodes, topics, services, actions, and TF assumptions
- Missions, maps, zones, safety, relocalization, docking, and shelf logic
- Flask UI backend and ROS bridge integration
- Hardware and sensor integration points
- Build, run, testing, rosbag, and debugging workflows
- Safe modification guidance
- Technical debt, risks, and a practical roadmap

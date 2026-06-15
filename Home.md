
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=170&text=OpenRosWarehouse&fontAlign=50&fontAlignY=38&desc=ROS%202%20Warehouse%20UGV%20Software%20Platform&descAlign=50&descAlignY=60" width="100%" alt="OpenRosWarehouse header">
</p>
<h2 align="center"> Documentation: v1.0.0-beta </h2>

<p align="center">
  <b>Developed at NEXT Robotics Lab Co., Ltd.</b>
</p>

<p align="center">
  <b>ROS 2 based warehouse UGV software for robot operation, maps, missions, docking workflows, safety logic and developer tools.</b>
</p>

<p align="center">
  <a href="User-Manual">
    <img src="https://img.shields.io/badge/Open-User%20Manual-blue?style=for-the-badge">
  </a>
  <a href="Developers-Guide">
    <img src="https://img.shields.io/badge/Open-Developers%20Guide-green?style=for-the-badge">
  </a>
</p>

<br>

## System Description

OpenRosWarehouse is a ROS 2-based autonomous mobile robot platform for warehouse environments. It combines 12 custom ROS 2 nodes managing zones, navigation, safety, maps, missions, and shelf docking, with a Flask web server (port 5000) and a rosbridge WebSocket bridge (port 9090) that expose the full robot state and control surface to a browser-based operator UI. The stack is launched from a single entry point (`zone_nav_ui.launch.py`) which brings up the management plane first, then lets `stack_manager` spawn Nav2 or SLAM as isolated subprocesses so crashes in Nav2 do not kill the core nodes. All structured state — zones, paths, layouts, missions, robot profiles, users — is persisted in a SQLite database at `~/DB/robot_data.db`.

---

## System Architecture

```mermaid
graph TD
    subgraph Browser["Browser / Electron App"]
        UI[Operator UI - HTTP polling]
        ROSLIB[ROSLIB WebSocket client]
    end

    subgraph WebLayer["next_ros2ws_web - Flask + RosBridge"]
        Flask[zone_web_ui.py - Flask - port 5000]
        RB[RosBridge node - in-process ROS2 node]
    end

    subgraph Rosbridge["rosbridge_server - port 9090"]
        RBW[rosbridge_websocket]
    end

    subgraph CoreNodes["next_ros2ws_core - Core ROS2 Nodes"]
        ZM[zone_manager]
        NA[navigation_arbitrator]
        CM[control_mode_manager]
        MM[mission_manager]
        SC[safety_controller]
        MapM[map_manager]
        MLL[map_layer_manager]
        MEM[map_editor_manager]
        SM[settings_manager]
        KZP[keepout_zone_publisher]
        STK[stack_manager]
        MS[mode_switcher]
    end

    subgraph Tools["next_ros2ws_tools"]
        ScanM[scan_merger]
        AR[auto_reloc]
        DBV[db_viewer optional]
    end

    subgraph Shelf["next2_shelf_simple"]
        SD[shelf_detector]
        SGR[shelf_geometric_refiner]
    end

    subgraph Nav2Layer["Nav2 + SLAM subprocesses managed by stack_manager"]
        Nav2[Nav2 AMCL planner controller]
        SLAM[slam_toolbox]
    end

    subgraph NavCtrl["next_nav2_controller"]
        CTRL[Custom Nav2 controller plugin]
    end

    subgraph Interfaces["next_ros2ws_interfaces"]
        MSG[custom msg srv action]
    end

    subgraph Persistence["Persistence"]
        DB[(SQLite robot_data.db)]
        YAML[YAML config files]
    end

    subgraph HW["Hardware"]
        MUX[twist_mux]
        WHEEL[Wheel driver]
        LIDAR[scan + scan2]
    end

    UI -->|HTTP| Flask
    ROSLIB -->|WebSocket| RBW
    Flask --> RB
    RB <-->|ROS2 topics/services| CoreNodes
    RBW <-->|ROS2 topics| CoreNodes
    CoreNodes <--> DB
    RB <--> DB
    STK -->|subprocess spawn| Nav2Layer
    Nav2Layer -->|cmd_vel| MUX
    ScanM --> SC
    LIDAR --> ScanM
    LIDAR --> SC
    SD --> SGR
    SGR -->|shelf/refined_status_json| ZM
    PGVR --> PGVL
    PGVL -->|/initialpose| Nav2
    ZM -->|set_motion_intent service| CTRL
    MUX --> SC
    SC --> WHEEL
    KZP -->|costmap filter masks| Nav2
    MS -->|twist_mux locks| MUX
    CoreNodes -.-> YAML
    CoreNodes -.-> Interfaces
```

---

## Quick Links

### Developer Manual

| Section | Description |
|---|---|
| [Developers Guide](Developers-Guide) | Entry point, reading map, suggested paths |
| [Repository Overview](Developer-Manual-Repository-Overview) | Full source tree, packages, architecture, DB schema |
| [Runtime And Launch](Developer-Manual-Runtime-And-Launch) | Node startup order, launch args, communication diagram |
| [ROS2 Nodes And Interfaces](Developer-Manual-ROS2-Nodes-And-Interfaces) | Topics, services, actions for each node |
| [Subsystems And Algorithms](Developer-Manual-Subsystems-And-Algorithms) | Zone arrival, shelf docking, safety, path following |
| [Build, Test, And Workflow](Developer-Manual-Build-Test-And-Workflow) | colcon build, launch commands, development workflow |
| [Debugging And Safe Modification](Developer-Manual-Debugging-And-Safe-Modification) | Safe change guide, risk levels, debug patterns |
| [Integration, Risks, And Roadmap](Developer-Manual-Integration-Risks-And-Roadmap) | Technical debt, known risks, roadmap |

### User Manual

| Section | Description |
|---|---|
| [User Manual](User-Manual) | Overview of all operator features |
| [Home Tab](Home-Tab) | Robot status, connection, quick actions |
| [Robot Connection](Robot-Connection) | Connecting to robot from desktop app |
| [Map Usage](User-Manual-Map-Usage) | Maps, layers, editor |
| [Mission Usage](User-Manual-Mission-Usage) | Zones, paths, sequences |
| [Docking Actions](User-Manual-Docking-Actions) | Shelf detection and docking workflows |
| [Settings](User-Manual-Settings) | Robot profiles, network, user management |

---

## Package Overview

| Package | Description | Key Files |
|---|---|---|
| `ugv_bringup` (`src/ui_ws`) | Launch files, URDF/Xacro, maps, robot config, operational scripts | `launch/zone_nav_ui.launch.py`, `config/robot.yaml`, `config/twist_mux.yaml`, `config/active_map_config.yaml` |
| `next_ros2ws_core` | Safety, zones, missions, maps, stack control, DB-backed state managers | `zone_manager.py`, `safety_controller.py`, `mission_manager.py`, `stack_manager.py`, `db_manager.py` |
| `next_ros2ws_web` | Flask UI, ROS bridge, robot profile tooling, settings and deployment workflows | `zone_web_ui.py`, `ros_bridge.py`, `next_ops.py`, `web/templates/`, `web/static/` |
| `next_ros2ws_tools` | Relocalization, scan processing, TF helpers, DB viewer | `scan_merger.py`, `auto_reloc.py`, `db_viewer.py`, `odom_tf_bridge.py` |
| `next_ros2ws_interfaces` | Custom ROS2 message, service, and action definitions | `msg/Zone.msg`, `srv/SaveZone.srv`, `action/GoToZone.action` |
| `next_nav2_controller` | Custom Nav2 controller plugin with `SetMotionIntent` service | `src/`, `plugin_description.xml` |
| `next2_shelf_simple` | Shelf detector, geometric refiner, docking geometry | `shelf_detector.py`, `shelf_geometric_refiner.py`, `shelf_docking.py` |
| `map_editor` | Standalone legacy map editor (currently `COLCON_IGNORE`d) | `src/map_editor_server.py` |
COLCON_IGNORE`d) | `src/map_editor_server.py` |

# Developer Manual: Debugging And Safe Modification

Part of the [Developers Guide](Developers-Guide).

## 17. Debugging Manual

### 17.1 Common Build Errors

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

### 17.2 Common Launch Errors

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

### 17.3 Common Runtime Errors

Symptom: robot never moves in autonomous mode.

- Likely causes:
  - `twist_mux` lock policy wrong
  - `safety_controller` blocking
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

Symptom: Nav2 “Failed to make progress”.

- Likely causes:
  - command source locked incorrectly
  - path corridor too strict
  - controller/path parameters too aggressive
- Files:
  - `src/next_ros2ws_core/src/zone_manager.py`
  - `src/ui_ws/config/nav2_params.yaml`
  - `src/ui_ws/config/twist_mux.yaml`

Symptom: safety node sees no scans.

- Likely cause: QoS mismatch.
- Files:
  - `src/next_ros2ws_core/src/safety_controller.py`
  - `src/next_ros2ws_tools/src/scan_merger.py`
- Expected: sensor subscriptions use `BEST_EFFORT`.

Symptom: shelf docking aborts before insertion.

- Likely causes:
  - refined shelf candidate unstable
  - opening width insufficient
  - live geometry/yaw trim thresholds too tight
- Files:
  - `src/next_ros2ws_core/src/zone_manager.py`
  - `src/next2_shelf_simple/next2_shelf_simple/shelf_detector.py`
  - `src/next2_shelf_simple/next2_shelf_simple/shelf_geometric_refiner.py`

Symptom: relocalization says success but robot pose is wrong.

- Likely causes:
  - ambiguous warehouse geometry
  - keepout mask unavailable or too lenient
  - validation thresholds too permissive
- Files:
  - `src/next_ros2ws_tools/src/auto_reloc.py`
  - `src/next_ros2ws_tools/config/relocalization_params.yaml`

### 17.4 Common TF Issues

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

### 17.5 Common UI/Backend Issues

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

## 18. How To Safely Modify The Codebase

### 18.1 Add A New ROS 2 Node

Inspect and edit:

- package `setup.py` or `CMakeLists.txt`
- package `package.xml`
- new source file under the correct package `src/...`
- launch file under `src/ui_ws/launch/`
- config section in `src/ui_ws/config/robot.yaml` if the node is configurable

Also:

- decide whether the node belongs in the management plane or should be stack-scoped
- add tests if the node contains control logic

### 18.2 Add A New Package

Inspect:

- `src/`
- `src/ui_ws/scripts/sync_workspace_mirror.py`
- `src/ui_ws/package.xml` if bringup depends on the package

Then:

- add `package.xml`
- update mirror tooling if needed
- add launch integration only after deciding ownership and startup mode

### 18.3 Add A New Topic

Inspect:

- `src/next_ros2ws_core/src/topic_catalog.py`
- `src/next_ros2ws_web/src/ros_bridge.py`
- `src/next_ros2ws_core/src/settings_manager.py`

If the topic is UI-configurable:

- add a default to `topic_catalog.py`
- add route/UI exposure if needed
- ensure DB-backed UI mappings can override it cleanly

### 18.4 Add A New Service

Inspect:

- `src/next_ros2ws_interfaces/srv/`
- `src/next_ros2ws_interfaces/CMakeLists.txt`
- provider node in `next_ros2ws_core` or `next_ros2ws_tools`
- `RosBridge` and `zone_web_ui` if the web API should expose it

### 18.5 Add A New Parameter

Inspect:

- node source file
- `src/ui_ws/config/robot.yaml` or `nav2_params.yaml`
- relevant route/editor APIs if the parameter should be editable at runtime

Guidance:

- prefer `robot.yaml` for custom Python nodes
- prefer `nav2_params.yaml` for Nav2-owned parameters

### 18.6 Add A Launch Argument

Inspect:

- `src/ui_ws/launch/zone_nav_ui.launch.py`
- `src/next_ros2ws_core/src/stack_manager.py` if the argument affects stack mode

Keep launch arguments consistent across:

- main launch
- simulation launch
- direct navigation/slam launches when applicable

### 18.7 Add A UI Feature

Inspect:

- `src/next_ros2ws_web/src/zone_web_ui.py`
- `src/next_ros2ws_web/src/ros_bridge.py`
- related template in `src/next_ros2ws_web/web/templates/`
- related static JS/CSS under `src/next_ros2ws_web/web/static/`

Guidance:

- keep route handlers thin
- put ROS/domain logic in `RosBridge`
- put reusable policy/validation in `next_ops.py` if it is not ROS-specific

### 18.8 Add A Backend Endpoint

Inspect:

- `zone_web_ui.py` for route
- `RosBridge` for implementation
- `next_ops.py` for permission or validation helpers

### 18.9 Add A New Robot Config Option

Inspect:

- `src/next_ros2ws_web/src/ros_bridge.py`
- `src/next_ros2ws_web/src/next_ops.py`
- `src/ui_ws/config/robot_profiles/*.yaml`
- `src/ui_ws/config/robot_runtime_config/`

### 18.10 Add A New Navigation Behavior

Choose the right layer first:

- Nav2 controller behavior change: `next_nav2_controller`
- semantic zone/path sequencing change: `zone_manager`
- public request arbitration change: `navigation_arbitrator`
- mission-level sequencing change: `mission_manager`

### 18.11 Add A New Sensor

Inspect:

- `src/ui_ws/urdf/*.xacro`
- `src/ui_ws/config/robot_profiles/*.yaml`
- `scan_merger`, `RosBridge`, or safety code if the sensor changes runtime perception

### 18.12 Add A New Safety Rule

Inspect:

- `src/next_ros2ws_core/src/safety_controller.py`
- `src/next_ros2ws_core/src/keepout_zone_publisher.py`
- `src/ui_ws/config/robot.yaml`

Be careful:

- command gating is safety-critical
- keepout bridge semantics must stay consistent with costmap filters

### 18.13 Add A New Test

Good targets:

- pure logic in `next_ros2ws_core` helper modules
- `RosBridge` storage and normalization routines
- route-level behavior in `zone_web_ui.py`

Best missing targets:

- `zone_manager`
- `safety_controller`
- `scan_merger`
- `auto_reloc`

### 18.14 Update Documentation After Changes

Update:

- this manual
- `wiki/Home.md` if the operational entry points change
- `src/ui_ws/README.md` only after confirming it still reflects the live architecture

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
  - [ ] Map Stitching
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

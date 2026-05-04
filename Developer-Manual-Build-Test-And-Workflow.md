# Developer Manual: Build, Test, And Workflow

Part of the [Developers Guide](Developers-Guide).

## 15. Build, Run, And Development Workflow

### 15.1 Build

Recommended full build from repository root:

```bash
cd /home/next/testBuild
colcon build --symlink-install
source install/local_setup.bash
```

Package-specific builds:

```bash
colcon build --symlink-install --packages-select next_ros2ws_web
colcon build --symlink-install --packages-select next_ros2ws_core
colcon build --symlink-install --packages-select next_nav2_controller
```

### 15.2 Environment Setup

```bash
source /opt/ros/humble/setup.bash
source /home/next/testBuild/install/local_setup.bash
```

The repository also includes `test.sh`, which explicitly clears overlay variables before launching:

```bash
./test.sh
```

### 15.3 Launch Main System

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py
```

With auto Nav2 startup:

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py stack_startup_mode:=nav
```

With auto SLAM startup:

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py stack_startup_mode:=slam
```

### 15.4 Launch Navigation Only

```bash
ros2 launch ugv_bringup navigation.launch.py
```

### 15.5 Launch Localization Only

```bash
ros2 launch ugv_bringup localization_launch.py
```

### 15.6 Launch SLAM Only

```bash
ros2 launch ugv_bringup slam.launch.py
```

### 15.7 Launch Simulation

```bash
ros2 launch ugv_bringup launch_sim.launch.py use_sim_time:=true
```

Note:

- this may require a missing `worlds/` asset not tracked in this repo snapshot.

### 15.8 Launch Web UI Only

```bash
ros2 run next_ros2ws_web zone_web_ui
```

### 15.9 Desktop Shell

```bash
cd desktop_app
npm install
npm start
```

### 15.10 Useful ROS Debug Commands

```bash
ros2 node list
ros2 topic list
ros2 service list
ros2 action list
ros2 topic echo /control_mode
ros2 topic echo /safety/obstacle_stop_active
ros2 topic echo /shelf/refined_status_json
ros2 service call /stack/status std_srvs/srv/Trigger "{}"
ros2 service call /safety/status std_srvs/srv/Trigger "{}"
ros2 action info /go_to_zone
ros2 action info /zone_follow_path
ros2 param dump /controller_server
ros2 lifecycle get /bt_navigator
ros2 run tf2_ros tf2_echo map base_footprint
ros2 run tf2_tools view_frames
sqlite3 ~/DB/robot_data.db '.tables'
```

### 15.11 Rosbag Workflows

Record a useful navigation/safety bag:

```bash
ros2 bag record \
  /scan /scan2 /scan_combined /scan_combined_cloud \
  /amcl_pose /odometry/filtered /tf /tf_static \
  /plan /global_plan /control_mode \
  /shelf/status_json /shelf/refined_status_json \
  /safety/obstacle_stop_active /set_estop
```

Replay:

```bash
ros2 bag play <bag_dir> --clock
```

Then launch nodes with:

```bash
use_sim_time:=true
```

## 16. Testing And Validation

### 16.1 Existing Tests

Core logic tests:

- `src/next_ros2ws_core/test/test_docking_gate.py`
- `src/next_ros2ws_core/test/test_docking_insertion_controller.py`
- `src/next_ros2ws_core/test/test_docking_motion_gate.py`
- `src/next_ros2ws_core/test/test_docking_supervisor.py`

Web tests:

- `src/next_ros2ws_web/test/test_next_ops.py`
- `src/next_ros2ws_web/test/test_next_routes.py`
- `src/next_ros2ws_web/test/test_profile_storage.py`

Lint-style tests:

- `test_flake8.py`
- `test_pep257.py`
- `test_copyright.py`

Bringup validation:

- `src/ui_ws/scripts/verify_my_bot_source.py`
- `src/ui_ws/scripts/sync_workspace_mirror.py`

### 16.2 Run Tests

```bash
colcon test --event-handlers console_direct+
colcon test-result --verbose
```

Package-specific:

```bash
colcon test --packages-select next_ros2ws_core
colcon test --packages-select next_ros2ws_web
```

Standalone integrity checks:

```bash
python3 src/ui_ws/scripts/verify_my_bot_source.py --source-root src/ui_ws --allow-missing-install
python3 src/ui_ws/scripts/sync_workspace_mirror.py --check --allow-missing-mirror
```

### 16.3 What Is Well Covered

- Docking helper logic
- Profile storage migration and bundle generation
- Some web route permission behavior

### 16.4 What Is Missing

- No end-to-end launch tests
- No Nav2 integration tests
- No `zone_manager` behavioral tests despite it being the largest core file
- No `safety_controller` behavioral tests
- No `scan_merger` or `auto_reloc` algorithm tests
- No simulation smoke tests in CI
- No hardware contract tests for topics/frames

### 16.5 Recommended Validation Checklist

After touching navigation:

- start Nav2
- send a `GoToZone` request
- send a `FollowPath` request
- confirm `/cmd_vel_mux_out` and final wheel command topic behave correctly

After touching safety:

- confirm obstacle stop triggers
- confirm manual mode still allows escape behavior
- confirm `/safety/nav2_keepout_active` and masks update

After touching shelf/docking:

- test detector enable/disable
- test refined status publication
- test a goal pose handoff path on bagged or live data

After touching robot-profile code:

- run `test_next_ops.py`
- run `test_profile_storage.py`
- create, clone, select, and snapshot a profile through API routes


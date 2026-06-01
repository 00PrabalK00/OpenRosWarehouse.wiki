# Developer Manual: Build, Test, And Workflow

Part of the [Developers Guide](Developers-Guide).

---

## 1. Build Workflow

### 1.1 Environment Setup

Source ROS 2 Humble before every build or launch session:

```bash
source /opt/ros/humble/setup.bash
```

If you have additional dependency workspaces (EKF, custom motor controller), source them too:

```bash
source /home/next/next_ros2/install/local_setup.bash
source /home/next/next_EKF/install/local_setup.bash
```

### 1.2 Full Workspace Build

Always run from the workspace root:

```bash
cd /home/next/testBuild
colcon build --symlink-install
source install/local_setup.bash
```

`--symlink-install` is not optional. Without it, every Python file edit requires a rebuild because the install tree contains copies, not symlinks.

### 1.3 Selective Package Build

Rebuild only what you changed to save time:

```bash
# Web UI and Flask routes
colcon build --symlink-install --packages-select next_ros2ws_web

# Core ROS 2 nodes
colcon build --symlink-install --packages-select next_ros2ws_core

# Custom Nav2 controller plugin
colcon build --symlink-install --packages-select next_nav2_controller

# Multiple packages together
colcon build --symlink-install --packages-select next_ros2ws_core next_ros2ws_web
```

### 1.4 Interface Package — Mandatory Rebuild Order

If you change any `.msg`, `.srv`, or `.action` file in `next_ros2ws_interfaces`, follow this exact sequence:

```bash
# Step 1: rebuild interfaces first
colcon build --symlink-install --packages-select next_ros2ws_interfaces

# Step 2: re-source to pick up new generated stubs
source install/local_setup.bash

# Step 3: rebuild all dependent packages
colcon build --symlink-install
```

Skipping step 2 leaves stale Python stubs in `install/` and produces cryptic `ModuleNotFoundError` or attribute errors at runtime.

### 1.5 Install Dependencies

When pulling changes that add new ROS package dependencies:

```bash
cd /home/next/testBuild
rosdep install --from-paths src --ignore-src -r -y
```

### 1.6 Clean Environment Launch Script

Use `test.sh` when you suspect overlay contamination from a previous workspace:

```bash
./test.sh
```

This script strips stale `AMENT_PREFIX_PATH`, `COLCON_PREFIX_PATH`, and other overlay variables from the shell before sourcing and launching. It is the reference launch method for CI and hardware testing.

To trigger an automatic build before launch:

```bash
NEXT_AUTO_BUILD=1 ./test.sh
```

### 1.7 Verify Install / Source Sync

After building, confirm the install tree matches the source tree:

```bash
python3 src/ui_ws/scripts/verify_my_bot_source.py \
  --source-root src/ui_ws \
  --allow-missing-install
```

Verify robot profile mirror is in sync with the database:

```bash
python3 src/ui_ws/scripts/sync_workspace_mirror.py --check --allow-missing-mirror
```

---

## 2. Running the System

### 2.1 Full Launch (Core + Nav2)

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py stack_startup_mode:=nav
```

### 2.2 Core Only (No Nav2)

```bash
ros2 launch ugv_bringup zone_nav_ui.launch.py
```

### 2.3 Simulation

```bash
# Terminal 1: Gazebo simulation stack
ros2 launch ugv_bringup launch_sim.launch.py use_sim_time:=true

# Terminal 2: Management plane against simulation
ros2 launch ugv_bringup zone_nav_ui.launch.py use_sim_time:=true stack_startup_mode:=nav
```

### 2.4 Web UI Node Only (No Full ROS Stack)

For isolated web UI development:

```bash
ros2 run next_ros2ws_web zone_web_ui
```

### 2.5 Desktop App

```bash
cd desktop_app
npm install
npm start
```

---

## 3. Testing

### 3.1 Run All Tests

```bash
colcon test --event-handlers console_direct+
colcon test-result --verbose
```

### 3.2 Run Tests for Specific Packages

```bash
# Core node logic (docking helpers)
colcon test --packages-select next_ros2ws_core

# Web operations and routes
colcon test --packages-select next_ros2ws_web
```

### 3.3 Existing Test Files

**Core package (`src/next_ros2ws_core/test/`):**

| File | Scope |
|---|---|
| `test_docking_gate.py` | Docking pre-entry qualification logic |
| `test_docking_insertion_controller.py` | Insertion controller behavior |
| `test_docking_motion_gate.py` | Lease/epoch motion gating |
| `test_docking_supervisor.py` | Docking supervisor state machine |

**Web package (`src/next_ros2ws_web/test/`):**

| File | Scope |
|---|---|
| `test_next_ops.py` | Robot model helpers, permission logic, bundle generation |
| `test_next_routes.py` | Selected Flask route behavior and permission enforcement |
| `test_profile_storage.py` | Profile storage migration and mirror syncing |

**Lint tests (auto-run by colcon):**

- `test_flake8.py` — PEP 8 compliance
- `test_pep257.py` — Docstring conventions
- `test_copyright.py` — License header presence

### 3.4 Ad-Hoc Database Validation

```bash
python3 src/next_ros2ws_core/scripts/verify_db.py
```

Also inspect directly:

```bash
sqlite3 ~/DB/robot_data.db '.tables'
sqlite3 ~/DB/robot_data.db 'SELECT name, type FROM zones LIMIT 10;'
```

### 3.5 What Is Not Tested

These gaps are known and represent the highest regression risk:

- `zone_manager` (8,883-line file, no tests)
- `safety_controller` (no behavioral tests)
- `stack_manager` (no subprocess lifecycle tests)
- End-to-end navigation (no Nav2 integration tests)
- Launch file smoke tests (no node-list check in CI)
- Simulation integration (no automated Gazebo tests)

---

## 4. Development Workflow

### 4.1 End-to-End Loop

```mermaid
flowchart TD
    A[Identify the function to change] --> B
    B["Run gitnexus_impact\n(target: symbolName, direction: upstream)"] --> C
    C{Risk level?}
    C -->|LOW / MEDIUM| D[Edit in source under src/]
    C -->|HIGH / CRITICAL| E[Warn user and confirm before proceeding]
    E --> D
    D --> F[colcon build --symlink-install\n--packages-select affected_pkg]
    F --> G[source install/local_setup.bash]
    G --> H[Run unit tests\ncolcon test --packages-select ...]
    H --> I{Tests pass?}
    I -->|No| D
    I -->|Yes| J[Manual smoke test\nros2 launch ugv_bringup zone_nav_ui.launch.py]
    J --> K[Verify in web UI at localhost:5000]
    K --> L["Run gitnexus_detect_changes\n(scope: staged)"]
    L --> M{Scope as expected?}
    M -->|No| D
    M -->|Yes| N[git add specific files\ngit commit]
    N --> O[npx gitnexus analyze\n-- refresh index after commit]
```

### 4.2 Impact Analysis Before Every Edit

Per the repository rules: **never edit a function, class, or method without first running impact analysis.**

```bash
# In practice, via the GitNexus MCP tools in Claude Code:
gitnexus_impact({target: "zone_manager", direction: "upstream"})
gitnexus_context({name: "safety_controller"})
```

If impact returns HIGH or CRITICAL risk, report the blast radius to the user and confirm before proceeding.

### 4.3 Test in Simulation First

For any change that touches navigation, safety, or docking logic, test in simulation before hardware:

```bash
# Launch simulation
ros2 launch ugv_bringup launch_sim.launch.py use_sim_time:=true

# In a second terminal, test with the management plane
ros2 launch ugv_bringup zone_nav_ui.launch.py use_sim_time:=true stack_startup_mode:=nav
```

Use `ros2 bag record` to capture a scenario and replay it for regression testing:

```bash
ros2 bag record \
  /scan /scan2 /amcl_pose /odometry/filtered /tf /tf_static \
  /control_mode /safety/obstacle_stop_active

# Replay
ros2 bag play <bag_dir> --clock
```

### 4.4 Database Schema Changes

If you add a column or table to `db_manager.py`:

1. Add the `CREATE TABLE IF NOT EXISTS` or `ALTER TABLE` statement inside `_initialize_schema()`.
2. Use `IF NOT EXISTS` and `ALTER TABLE ... ADD COLUMN` only — never `DROP TABLE` or `DROP COLUMN`.
3. Increment `self._schema_version`.
4. Test against an existing database to confirm the schema migration is non-destructive.
5. Run `verify_db.py` after the change.

Never add a `NOT NULL` column without a default value when the table may already have rows.

---

## 5. Git Workflow

### 5.1 Branch Naming

| Type | Pattern | Example |
|---|---|---|
| Feature | `feat/<short-description>` | `feat/add-path-export` |
| Bug fix | `fix/<short-description>` | `fix/mission-token-race` |
| Refactor | `refactor/<short-description>` | `refactor/split-ros-bridge` |
| Documentation | `docs/<short-description>` | `docs/update-launch-reference` |
| Chore | `chore/<short-description>` | `chore/remove-legacy-params` |

### 5.2 Commit Message Standards

Follow the existing commit convention (from `git log`):

```
<type>: <imperative summary under 72 characters>

Optional body describing why the change was made,
not what was changed (the diff shows that).
```

Examples from recent history:
- `chore: integrate graph editor logic into zones and fix UI elements`
- `feat: implement role-based access control, network configuration endpoints, and advanced device config views`
- `feat: rebuild desktop connection manager to support multiple robots and health probing`

### 5.3 Pre-Commit Checklist

Run before every commit:

```bash
# 1. Confirm only expected symbols changed
gitnexus_detect_changes({scope: "staged"})

# 2. Run tests for affected packages
colcon test --packages-select next_ros2ws_core next_ros2ws_web
colcon test-result --verbose

# 3. Stage specific files only — avoid git add -A
git add src/next_ros2ws_web/src/zone_web_ui.py
git add src/next_ros2ws_core/src/zone_manager.py
# (etc.)

# 4. Commit
git commit -m "feat: <description>"

# 5. Refresh GitNexus index
npx gitnexus analyze
```

### 5.4 After Merging

After any merge to `main`:

```bash
npx gitnexus analyze
```

A PostToolUse hook in Claude Code handles this automatically after `git commit` and `git merge`. If running outside Claude Code, run it manually.

---

## 6. Adding a New ROS 2 Node

Follow all steps in order. Skipping any step is the most common source of "node not found" errors.

### Step 1: Create the Python Source File

Place the file in the correct package source directory:

```
src/next_ros2ws_core/src/my_new_node.py        # for core nodes
src/next_ros2ws_tools/src/my_new_node.py       # for tool/helper nodes
```

Minimal node skeleton:

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node


class MyNewNode(Node):
    def __init__(self):
        super().__init__('my_new_node')
        self.get_logger().info('MyNewNode started')


def main(args=None):
    rclpy.init(args=args)
    node = MyNewNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### Step 2: Register in `setup.py`

Add an entry to `console_scripts` in the package's `setup.py`:

```python
# src/next_ros2ws_core/setup.py
entry_points={
    'console_scripts': [
        # ... existing entries ...
        'my_new_node = next_ros2ws_core.my_new_node:main',
    ],
},
```

The format is `<executable-name> = <package>.<module>:<function>`.

### Step 3: Add to `package.xml` (if new dependencies)

If the node uses a package not already declared:

```xml
<depend>std_srvs</depend>
<depend>geometry_msgs</depend>
```

### Step 4: Rebuild and Source

```bash
colcon build --symlink-install --packages-select next_ros2ws_core
source install/local_setup.bash
```

Verify the executable is installed:

```bash
ros2 run next_ros2ws_core my_new_node --help
```

### Step 5: Add to `zone_nav_ui.launch.py`

Add a `Node` entry in `src/ui_ws/launch/zone_nav_ui.launch.py`:

```python
Node(
    package='next_ros2ws_core',
    executable='my_new_node',
    name='my_new_node',
    output='screen',
    parameters=[{'use_sim_time': use_sim_time}]
),
```

If the node needs params from `robot.yaml`, add it to the parameters list:

```python
parameters=[robot_yaml, {'use_sim_time': use_sim_time}],
```

If it should only launch conditionally, add a condition:

```python
condition=IfCondition(some_config_var),
```

### Step 6: Add New Interfaces (If Needed)

If the node needs new messages, services, or actions:

1. Add `.msg`/`.srv`/`.action` files to `src/next_ros2ws_interfaces/`
2. Register them in `src/next_ros2ws_interfaces/CMakeLists.txt`
3. Follow the **interface rebuild sequence** from Section 1.4

### Step 7: Test

```bash
# Start the launch file and verify node appears
ros2 launch ugv_bringup zone_nav_ui.launch.py
ros2 node list | grep my_new_node

# Check it is publishing/subscribing as expected
ros2 topic list
ros2 service list
```

---

## 7. Adding a New API Endpoint

The web API is defined in `zone_web_ui.py` (routes) and `ros_bridge.py` (ROS interaction logic). Keep routes thin — they validate input and delegate to `RosBridge` methods.

### Step 1: Add the Route in `zone_web_ui.py`

```python
@app.route('/api/my_feature', methods=['POST'])
def my_feature():
    data = request.json or {}
    param = str(data.get('param', '')).strip()
    if not param:
        return jsonify({'ok': False, 'message': 'param is required'}), 400
    result = _node().my_feature_action(param)
    return jsonify(result)
```

If the endpoint is motion-critical, add its path to `_MOTION_PATHS`:

```python
_MOTION_PATHS: frozenset = frozenset({
    # ... existing paths ...
    '/api/my_feature',
})
```

### Step 2: Add the Service Client Method in `ros_bridge.py`

```python
def my_feature_action(self, param: str) -> dict:
    """Call the /my_feature service."""
    from my_interfaces.srv import MyFeature
    if not hasattr(self, '_my_feature_client'):
        self._my_feature_client = self.create_client(
            MyFeature, '/my_feature'
        )
    req = MyFeature.Request()
    req.param = param
    resp, err = self._call_service(
        self._my_feature_client, req,
        wait_timeout=1.0, response_timeout=4.0
    )
    if err:
        return {'ok': False, 'message': err}
    return {'ok': resp.success, 'result': resp.result}
```

### Step 3: Rebuild and Verify

```bash
colcon build --symlink-install --packages-select next_ros2ws_web
source install/local_setup.bash
```

Test with curl:

```bash
# Without auth (dev environment with no password configured)
curl -X POST http://localhost:5000/api/my_feature \
  -H "Content-Type: application/json" \
  -d '{"param": "test_value"}'

# With auth (production environment)
# First login to get session cookie
curl -c /tmp/session.txt -X POST http://localhost:5000/api/next/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "your_password"}'

# Then use the session
curl -b /tmp/session.txt -X POST http://localhost:5000/api/my_feature \
  -H "Content-Type: application/json" \
  -d '{"param": "test_value"}'
```

---

## 8. Useful Debug Commands

### 8.1 ROS 2 Node and Topic Inspection

```bash
ros2 node list
ros2 topic list
ros2 service list
ros2 action list

# Verify key topics are publishing
ros2 topic echo /control_mode --once
ros2 topic echo /safety/obstacle_stop_active --once
ros2 topic echo /shelf/refined_status_json --once

# Check navigation action servers
ros2 action info /go_to_zone
ros2 action info /zone_follow_path

# Nav2 lifecycle (requires stack_startup_mode:=nav)
ros2 lifecycle get /bt_navigator
ros2 param dump /controller_server
```

### 8.2 Stack and Safety Services

```bash
ros2 service call /stack/status std_srvs/srv/Trigger "{}"
ros2 service call /safety/status std_srvs/srv/Trigger "{}"
```

### 8.3 TF Verification

```bash
# Expect: map → odom → base_footprint
ros2 run tf2_ros tf2_echo map base_footprint
ros2 run tf2_tools view_frames
```

### 8.4 Database Inspection

```bash
sqlite3 ~/DB/robot_data.db '.tables'
sqlite3 ~/DB/robot_data.db 'SELECT name, type, position_x, position_y FROM zones;'
sqlite3 ~/DB/robot_data.db 'SELECT username, role FROM users;'
```

### 8.5 Rosbag Recording

Record a complete navigation/safety session:

```bash
ros2 bag record \
  /scan /scan2 /scan_combined /scan_combined_cloud \
  /amcl_pose /odometry/filtered /tf /tf_static \
  /plan /global_plan /control_mode \
  /shelf/status_json /shelf/refined_status_json \
  /safety/obstacle_stop_active /set_estop
```

Replay with simulated clock:

```bash
ros2 bag play <bag_dir> --clock
# Launch nodes with: use_sim_time:=true
```

---

## 9. Validation Checklists

### 9.1 After Touching Navigation Code

- [ ] Start Nav2 (`stack_startup_mode:=nav`)
- [ ] Send a `GoToZone` request via the web UI or `curl`
- [ ] Send a `FollowPath` request
- [ ] Confirm `/cmd_vel_mux_out` and the final wheel command topic carry expected values
- [ ] Confirm the robot stops cleanly when the goal is cancelled

### 9.2 After Touching Safety Code

- [ ] Confirm obstacle stop triggers (simulate an obstacle or use the E-stop button)
- [ ] Confirm manual mode still allows escape behavior from an obstacle stop
- [ ] Confirm `/safety/nav2_keepout_active` and filter masks update when keepout zones change
- [ ] Run `test_docking_gate.py` and `test_docking_motion_gate.py`

### 9.3 After Touching Shelf / Docking Code

- [ ] Test detector enable and disable via the web UI
- [ ] Verify refined status publishes on `/shelf/refined_status_json`
- [ ] Test a goal pose handoff on bagged or live data
- [ ] Confirm `lift_up` and `lift_down` actions complete and restore safety gating

### 9.4 After Touching Robot Profile Code

- [ ] Run `colcon test --packages-select next_ros2ws_web`
- [ ] Create, clone, select, and snapshot a profile through the API routes
- [ ] Verify the mirror YAML at `src/ui_ws/config/robot_profiles/` matches the DB after a save

### 9.5 After Touching `next_ops.py`

- [ ] Run `colcon test --packages-select next_ros2ws_web`
- [ ] Verify `test_next_ops.py` and `test_next_routes.py` pass
- [ ] Test login, logout, and permission checks manually in the web UI

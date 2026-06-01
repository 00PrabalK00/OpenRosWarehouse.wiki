# Developer Manual: Integration Risks And Roadmap

Part of the [Developers Guide](Developers-Guide).

---

## 3. Integration Risks

### 3.1 `twist_mux` Hard Dependency

`zone_nav_ui.launch.py` calls `get_package_share_directory('twist_mux')` at `generate_launch_description()` time. If the package is not installed, the entire launch file fails before any node starts — with an unambiguous error.

**Action:** Ensure `twist_mux` is installed via apt before launch. This is correct by design as a forcing function.

### 3.2 Multiple Workspace-Root Resolution Implementations

The pattern of resolving the workspace root directory is independently reimplemented in:

- `map_manager.py`
- `map_editor_manager.py`
- `nav2_bringup_wrapper.launch.py`
- `navigation.launch.py`
- `ros_bridge.py`

Any change to the workspace layout (e.g., moving the `src/ui_ws/` directory) requires updating all of these independently. A divergence causes silent misconfiguration where one node finds maps/configs while another does not.

### 3.3 Robot Profile Mirror Drift

Robot profiles have two representations:
- **Authoritative:** database-backed storage managed by `RosBridge`
- **Mirror YAML files:** `src/ui_ws/config/robot_profiles/*.yaml`

The mirror files can drift from the DB if profiles are modified through the web UI but the mirror sync logic is not triggered. This causes confusion when the YAML files are inspected directly and do not match system behavior.

Run `src/ui_ws/scripts/sync_workspace_mirror.py --check` to detect drift.

### 3.4 Shelf Safety Profile — Silent Proceed on Missing Profile

When `lift_up` is executed, the system attempts to disable distance safety gating for shelf insertion. If the load safety profile is absent or fails to apply, the node logs an error but does not abort the operation. The robot may execute shelf insertion with the standard (narrower) safety envelope rather than the load-width-expanded one.

**Verification:** After any shelf docking attempt, check the log for `Could not disable distance safety for shelf insertion` warnings.

### 3.5 HTTP Polling Latency

All UI state updates are polled over HTTP. There is no push/WebSocket notification for state changes from the Flask side. Expected latencies:

| Event | Typical Latency |
|---|---|
| Zone navigation status update | 100–500 ms |
| Mission state change | 100–500 ms |
| Safety state change | 100–500 ms |

For time-critical feedback (e.g., E-stop confirmation), rely on the `rosbridge_websocket` topic subscription in the browser rather than polling.

### 3.6 ROS Service Default Timeout

`RosBridge._call_service()` defaults to `wait_timeout=1.0s` and `response_timeout=4.0s`. If a node is slow to start (common immediately after launch), service calls from the web UI will fail with "timeout" errors. The web UI retries on user action, not automatically.

Allow ~10 seconds after launch before exercising the full API, particularly nav and stack endpoints.

### 3.7 Large Monolithic Files

Three files dominate maintenance risk:

| File | Lines | Risk |
|---|---|---|
| `src/next_ros2ws_web/src/ros_bridge.py` | 15,134 | Application service layer: mixing profile management, map serving, path execution, Nav2 bridging, and robot diagnostics in one class |
| `src/next_ros2ws_core/src/zone_manager.py` | 8,883 | Navigation semantics, shelf docking, path execution, and CRUD in one node |
| `src/next_ros2ws_web/src/zone_web_ui.py` | 3,272 | Flask routes, session logic, camera serving, and scan rendering in one file |

Any feature addition to these files has a proportionally high probability of introducing regressions. Always run the test suite and perform manual smoke testing after any change to these files.

### 3.8 DB Thread Safety

`DatabaseManager` uses short-lived connections via the `_get_connection()` context manager. Each call opens, uses, and closes a SQLite connection. This is correct for multi-threaded Flask but has two implications:

1. **No persistent connection to close:** The `close()` method at line 1232 checks `hasattr(self._local, 'connection')`. Since the architecture does not maintain a persistent per-thread connection, this method is effectively a no-op in normal operation. It is safe to call.
2. **Write serialization:** Multiple concurrent write operations (e.g., zone save + mission update) are serialized by SQLite's write lock, not by any application-level lock. This is fine for the current single-robot use case but becomes a bottleneck if write frequency increases.

---

## 4. Deployment Checklist

Complete all items before exposing the system to any non-development network:

- [ ] Change admin password from default `admin` via `/api/next/users` or direct DB write
- [ ] Set `NEXT_WEB_UI_SESSION_SECRET` to a cryptographically random 32-byte hex value
- [ ] Set `NEXT_DEV_UI_PASSWORD` or create `operator_access.local.yaml` with `dev_ui.password`
- [ ] Set `stack_startup_mode:=nav` (or `slam` for mapping deployments)
- [ ] Verify LiDAR topics match hardware: `/scan` (front), `/scan2` (rear)
- [ ] Confirm `db_path` directory exists and is writable by the ROS user
- [ ] Verify `src/ui_ws/config/robot.yaml` safety thresholds match the physical robot geometry
- [ ] Run `src/ui_ws/scripts/verify_my_bot_source.py` to confirm install/source sync
- [ ] Confirm `twist_mux` is installed: `ros2 pkg prefix twist_mux`
- [ ] If deploying with a reverse proxy, update CORS origins in `zone_web_ui.py` or configure the proxy to strip the `Origin` header

---

## 5. Performance Notes

### 5.1 HTTP Polling

The web UI polls REST endpoints for state updates. There are no server-sent events or WebSocket notifications from the Flask layer. Increase poll frequency in the frontend JavaScript only if the robot is physically responsive at that frequency; excessive polling adds CPU load to the Flask node.

### 5.2 Service Response Timeout

`_call_service()` default: `wait_timeout=1.0s`, `response_timeout=4.0s`. Total worst-case blocking per call: ~5.25 seconds (includes join timeout overhead). Endpoints that chain multiple service calls can take correspondingly longer.

### 5.3 Dotted Map Rendering

The `generate_dotted_map()` function in `dotted_map.py` is computationally expensive (Hough transform + segment clustering). It is cached with up to 12 entries (`_DOTTED_CACHE_MAX_ENTRIES`). Requesting the dotted overlay with a cache miss on a large map (>1000x1000 px) can block the Flask thread for several seconds. Use the `?dotted=true` flag on `/api/map` sparingly in high-frequency UI polling loops.

### 5.4 Scan Overlay Processing

`enable_ui_scan_overlay_processing:=true` (the default) enables scan-to-image rendering inside `zone_web_ui`. On resource-constrained hardware this adds ~10–30% CPU load to the web UI process. Disable it with `enable_ui_scan_overlay_processing:=false` if the live scan overlay is not needed.

### 5.5 Event Log Growth

The structured event log at `~/.next_ros2ws/next/events.jsonl` is append-only. On an active robot processing dozens of events per minute, this file can reach hundreds of megabytes over weeks. Add a logrotate rule or a cron job to archive and truncate it periodically.

---

## 6. Integration Points Reference

### 6.1 External Hardware Topics

| Topic | Type | Source |
|---|---|---|
| `/scan` | `sensor_msgs/LaserScan` | Front LiDAR |
| `/scan2` | `sensor_msgs/LaserScan` | Rear LiDAR |
| `/amcl_pose` | `geometry_msgs/PoseWithCovarianceStamped` | AMCL localization |
| `/odometry/filtered` | `nav_msgs/Odometry` | EKF fused odometry |
| `/tf`, `/tf_static` | `tf2_msgs/TFMessage` | Transform tree |
| `/wheel_controller/cmd_vel_unstamped` | `geometry_msgs/Twist` | Final wheel command |
| `/lift/cmd_rpm` | custom | Lift motor command |

### 6.2 Velocity Command Pipeline

```
Nav2 → /cmd_vel
Manual UI → /cmd_vel_joy
Mission path tracker → /cmd_vel_tracker
            ↓
        twist_mux
            ↓
    /cmd_vel_mux_out
            ↓
    safety_controller
            ↓
  /wheel_controller/cmd_vel_unstamped
```

`safety_controller` is the last gate. It can zero all motion regardless of `twist_mux` output.

---

## 7. Technical Debt Summary

### 7.1 Large Monoliths (Refactor Targets)

- `ros_bridge.py` (15,134 lines): mixes profile management, map serving, path execution, Nav2 bridging, diagnostics, and camera handling
- `zone_manager.py` (8,883 lines): mixes zone CRUD, path execution, shelf docking, and visualization
- `zone_web_ui.py` (3,272 lines): mixes route handling, session management, camera streaming, and scan rendering

### 7.2 Duplicate Logic

- Workspace-root resolution: reimplemented in 5+ files
- Dotted-map rendering: two implementations exist (the active `dotted_map.py` and a legacy path)
- Legacy YAML fallback logic: repeated across multiple manager nodes

### 7.3 Missing Test Coverage

- No tests for `zone_manager` (the largest, highest-risk file)
- No tests for `safety_controller`
- No tests for `stack_manager`
- No end-to-end launch or Nav2 integration tests
- No simulation smoke tests in CI

### 7.4 Generated Artifacts in Source

- `src/ui_ws/config/robot_profiles/artifacts/` contains generated URDF artifacts committed to the repository
- Robot profile mirror YAMLs can diverge from the DB-backed source of truth

---

## 8. Roadmap Opportunities

### 8.1 Immediate (Security / Correctness)

| Item | Benefit | Effort |
|---|---|---|
| Replace SHA-256 with bcrypt / argon2 for password storage | Eliminates rainbow table risk | Low: only `next_ops.py` changes |
| Enforce password change on first login | Closes default-credential exposure | Low: add a flag to the user record |
| Warn at launch if `NEXT_WEB_UI_SESSION_SECRET` is the default value | Makes misconfiguration visible | Trivial |
| Atomic mission token check + execution | Eliminates the race between `clear()` and in-flight goal | Medium: requires a lock around the dispatch+execute pair |

### 8.2 Short-Term (Test Coverage)

| Item | Benefit |
|---|---|
| Behavioral tests for `zone_manager` path execution | Prevent regressions in the highest-risk code path |
| Behavioral tests for `safety_controller` stop/resume logic | Verify safety logic without hardware |
| Replay-based tests for `scan_merger` and `auto_reloc` | Enable algorithm regression testing from bags |
| Launch smoke test (node list check) | Catch launch file regressions in CI |

### 8.3 Medium-Term (Architecture)

| Item | Benefit |
|---|---|
| Centralize workspace-root resolution into a single utility function | Eliminate the 5-way duplication |
| Differentiate dotted-map presets with real algorithm parameters | Make preset selection meaningful |
| Replace HTTP polling with server-sent events for state changes | Reduce UI latency from 100–500ms to <50ms |
| Move robot-profile deployment logic out of `RosBridge` | Reduce `RosBridge` size and responsibility scope |

### 8.4 Long-Term (Major Refactors)

| Item | Benefit |
|---|---|
| Split `RosBridge` into profile, map, path, safety, and diagnostics service adapters | Each adapter is independently testable and maintainable |
| Split `zone_manager` into CRUD, path execution, shelf docking, and visualization modules | Reduce the risk surface of any single change |
| Typed backend API layer separate from Flask route handlers | Enable unit-testing routes without Flask test client overhead |
| Realistic simulation world tracked in-repo with test fixtures | Enable automated navigation regression tests |
| Implement `schema:migrate` service capability end-to-end | Safe DB schema evolution without manual intervention |

### 8.5 Recommended Immediate Developer Actions

1. **Before any production deployment:** Complete all items in the deployment checklist in Section 4.
2. **Before adding large features to `ros_bridge.py` or `zone_manager.py`:** Refactor the target area into a smaller, testable module first.
3. **After any change to `safety_controller.py`:** Run the docking test suite and perform a manual E-stop test on hardware or in simulation.
4. **After any change to `next_ops.py`:** Run `colcon test --packages-select next_ros2ws_web` — `test_next_ops.py` and `test_next_routes.py` cover this file.
5. **When adding a new node that writes to the database:** Use the `_get_connection()` context manager pattern from `db_manager.py`, not a persistent connection.

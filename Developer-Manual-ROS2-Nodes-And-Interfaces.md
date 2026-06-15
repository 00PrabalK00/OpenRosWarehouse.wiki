# Developer Manual: ROS 2 Nodes and Interfaces

Part of the [Developers Guide](Developers-Guide).

---

## Overview

This page is the authoritative reference for every ROS 2 node, topic, service, and action interface in the `next_ros2ws_core`, `next_ros2ws_tools`, and `next_ros2ws_interfaces` packages. It documents the exact endpoint names, types, QoS policies, and design decisions that are verified directly from source code.

For system-level architecture and launch structure, see [Developer-Manual-Runtime-And-Launch](Developer-Manual-Runtime-And-Launch). For debugging guidance, see [Developer-Manual-Debugging-And-Safe-Modification](Developer-Manual-Debugging-And-Safe-Modification).

All endpoint names are the defaults from `topic_catalog.py`. Any deployment that sets `robot_namespace` will prefix every endpoint with `/{namespace}` — for example `/go_to_zone` becomes `/ugv01/go_to_zone`.

---

## Topic and Service Master Table

| Name | Direction | Type | Owner Node | Key Notes |
|------|-----------|------|------------|-----------|
| `/control_mode` | pub/sub | `std_msgs/String` | `control_mode_manager` | TRANSIENT_LOCAL QoS — late joiners receive current mode immediately |
| `/set_control_mode` | service | `SetControlMode` | `control_mode_manager` | Normalizes aliases; rejects invalid modes |
| `/set_estop` | pub/sub | `std_msgs/Bool` | `safety_controller` | Hard operator E-STOP only; published on 10 Hz timer |
| `/safety/emergency_stop` | service | `std_srvs/SetBool` | `safety_controller` | Triggers/clears E-STOP state |
| `/safety/override` | service | `std_srvs/SetBool` | `safety_controller` | Enables/disables manual safety override |
| `/safety/status` | service | `std_srvs/Trigger` | `safety_controller` | Returns JSON safety state string |
| `/safety/clear_state` | service | `std_srvs/Trigger` | `safety_controller` | Clears latched safety states |
| `/safety/localization_invalid` | pub | `std_msgs/Bool` | `safety_controller` | True when localization confidence reaches zero |
| `/safety/obstacle_stop_active` | pub | `std_msgs/Bool` | `safety_controller` | True when LiDAR/TTC obstacle stop is engaged |
| `/safety/override_active` | pub | `std_msgs/Bool` | `safety_controller` | True when manual override is engaged |
| `/safety/nav2_keepout_active` | pub | `std_msgs/Bool` | `safety_controller` | TRANSIENT_LOCAL — Nav2 keepout zone is blocking motion |
| `/safety/nav2_keepout_direction` | pub | `std_msgs/String` | `safety_controller` | TRANSIENT_LOCAL — direction being blocked (`forward`/`reverse`) |
| `/safety/nav2_speed_limit_percent` | pub | `std_msgs/UInt8` | `safety_controller` | TRANSIENT_LOCAL — active speed limit percentage (0-100) |
| `/safety/debug_markers` | pub | `visualization_msgs/MarkerArray` | `safety_controller` | RViz visualization of safety zones |
| `/safety/nav2_filter_bridge_ready` | sub | `std_msgs/Bool` | `safety_controller` | Consumed from `keepout_zone_publisher` |
| `/wheel_controller/cmd_vel_unstamped` | pub | `geometry_msgs/Twist` | `safety_controller` | Sole hardware writer — all other nodes must NOT write here |
| `/cmd_vel_mux_out` | sub | `geometry_msgs/Twist` | `safety_controller` | Upstream command input from twist_mux |
| `/amcl_pose` | sub | `geometry_msgs/PoseWithCovarianceStamped` | `safety_controller` | TRANSIENT_LOCAL sub; triggers localization confidence check |
| `/scan_combined_cloud` | sub | `sensor_msgs/PointCloud2` | `safety_controller` | BEST_EFFORT QoS — preferred obstacle source |
| `/scan` | sub | `sensor_msgs/LaserScan` | `safety_controller` | BEST_EFFORT — front lidar fallback |
| `/scan2` | sub | `sensor_msgs/LaserScan` | `safety_controller` | BEST_EFFORT — rear lidar fallback |
| `/go_to_zone` | action server | `GoToZone` | `navigation_arbitrator` | PUBLIC — all callers use this endpoint |
| `/zone_follow_path` | action server | `FollowPath` | `navigation_arbitrator` | PUBLIC — all callers use this endpoint |
| `/arbitrator/request_goal` | service | `RequestNavigation` | `navigation_arbitrator` | Service-based alternative to action goals |
| `/arbitrator/cancel_goal` | service | `CancelNavigation` | `navigation_arbitrator` | Cancels any active arbitrated goal |
| `/zone_manager/go_to_zone` | action server | `GoToZone` | `zone_manager` | PRIVATE — only `navigation_arbitrator` should call this |
| `/zone_manager/zone_follow_path` | action server | `FollowPath` | `zone_manager` | PRIVATE — only `navigation_arbitrator` should call this |
| `/save_zone` | service | `SaveZone` | `zone_manager` | Saves current robot pose as a named zone |
| `/delete_zone` | service | `DeleteZone` | `zone_manager` | Removes a zone by name |
| `/update_zone_params` | service | `UpdateZoneParams` | `zone_manager` | Updates type, speed, action, charge_duration |
| `/reorder_zones` | service | `ReorderZones` | `zone_manager` | Reorders zone display list |
| `/get_zones` | service | `GetZones` | `zone_manager` | Returns all Zone objects from DB |
| `/save_path` | service | `SavePath` | `zone_manager` | Saves an x/y coordinate path |
| `/delete_path` | service | `DeletePath` | `zone_manager` | Removes a path by name |
| `/get_paths` | service | `GetPaths` | `zone_manager` | Returns all Path objects |
| `/save_layout` | service | `SaveLayout` | `zone_manager` | Snapshots current zones+paths as a layout |
| `/load_layout` | service | `LoadLayout` | `zone_manager` | Restores zones+paths from a saved layout |
| `/delete_layout` | service | `DeleteLayout` | `zone_manager` | Removes a layout by name |
| `/get_layouts` | service | `GetLayouts` | `zone_manager` | Returns all Layout objects |
| `/set_max_speed` | service | `SetMaxSpeed` | `zone_manager` | Sets global navigation speed cap |
| `/set_safety_override` | service | `SetSafetyOverride` | `zone_manager` | Delegates to `/safety/override` |
| `/navigate_to_goal_pose` | service | `std_srvs/Trigger` | `zone_manager` | Triggers navigation to last received `/goal_pose` |
| `/goal_pose` | sub | `geometry_msgs/PoseStamped` | `zone_manager` | Receives one-shot pose goals from RViz or UI |
| `/shelf/status_json` | sub | `std_msgs/String` | `zone_manager`, `mission_manager` | JSON-encoded shelf state — NOT a custom type |
| `/shelf/set_enabled` | service client | `std_srvs/SetBool` | `zone_manager`, `mission_manager` | Calls out to shelf node |
| `/shelf/commit` | service client | `std_srvs/Trigger` | `zone_manager`, `mission_manager` | Commits shelf docking action |
| `/controller_server/set_parameters` | service client | `rcl_interfaces/SetParameters` | `zone_manager` | Configures Nav2 controller at runtime |
| `/controller_server/set_motion_intent` | service client | `SetMotionIntent` | `zone_manager` | Sets motion intent (NOT a Nav2 action — custom service) |
| `/mission/start_sequence` | service | `StartSequence` | `mission_manager` | Starts a zone sequence mission |
| `/mission/stop_sequence` | service | `StopSequence` | `mission_manager` | Stops active sequence |
| `/mission/sequence_status` | service | `GetSequenceStatus` | `mission_manager` | Returns current sequence progress |
| `/mission/status` | service | `GetMissionStatus` | `mission_manager` | Returns full mission state |
| `/mission/resume` | service | `ResumeMission` | `mission_manager` | Resumes an interrupted mission |
| `/mission/clear` | service | `ClearMissionState` | `mission_manager` | Clears persisted mission state |
| `/cmd_vel_tracker` | pub | `geometry_msgs/Twist` | `mission_manager` | Publishes shelf nudge commands during sequence |
| `/lift/status` | sub | `std_msgs/Int32` | `mission_manager` | Lift hardware state feedback |
| `/stack/set_mode` | service | `SetStackMode` | `stack_manager` | Switches Nav2/SLAM subprocess: `nav`, `slam`, `stop` |
| `/stack/status` | service | `std_srvs/Trigger` | `stack_manager` | Returns JSON subprocess status |
| `/stack/shutdown` | service | `std_srvs/Trigger` | `stack_manager` | Shuts down all managed subprocesses |
| `/map_manager/upload_map` | service | `UploadMap` | `map_manager` | Receives PGM+YAML, stores to maps/ directory |
| `/map_manager/set_active_map` | service | `SetActiveMap` | `map_manager` | Switches active map, updates config YAML |
| `/map_manager/get_active_map` | service | `GetActiveMap` | `map_manager` | Returns path to active map YAML |
| `/map_layers/get` | service | `GetMapLayers` | `map_layer_manager` | Returns all layer objects as JSON string |
| `/map_layers/add` | service | `AddMapLayerObject` | `map_layer_manager` | Adds an object to a named layer |
| `/map_layers/delete` | service | `DeleteMapLayerObject` | `map_layer_manager` | Removes an object by ID from a layer |
| `/map_layers/clear` | service | `ClearMapLayer` | `map_layer_manager` | Clears all objects in a layer |
| `/map_editor/preview` | service | `GetEditorMapPreview` | `map_editor_manager` | Returns base64-encoded PNG preview of current editor state |
| `/map_editor/overwrite` | service | `OverwriteEditorMap` | `map_editor_manager` | Writes a new edited map image |
| `/map_editor/save_current` | service | `SaveCurrentMap` | `map_editor_manager` | Saves editor buffer as permanent map |
| `/map_editor/reload` | service | `ReloadEditorMap` | `map_editor_manager` | Reloads map from disk into editor buffer |
| `/map_editor/export` | service | `ExportEditorMap` | `map_editor_manager` | Exports map with a given name |
| `/settings/get_mappings` | service | `GetUiMappings` | `settings_manager` | Returns UI topic mapping JSON |
| `/settings/save_mappings` | service | `SaveUiMappings` | `settings_manager` | Persists UI topic mapping overrides |
| `/twist_mux/locks/navigation` | pub | `std_msgs/Bool` | `mode_switcher` | Locks/unlocks navigation twist_mux slot |
| `/twist_mux/locks/tracker` | pub | `std_msgs/Bool` | `mode_switcher` | Locks/unlocks tracker twist_mux slot |
| `/twist_mux/locks/joystick` | pub | `std_msgs/Bool` | `mode_switcher` | Locks/unlocks joystick twist_mux slot |
| `/map` | sub | `nav_msgs/OccupancyGrid` | `keepout_zone_publisher` | Source map for rasterizing filter masks |
| `/costmap_filter_info` | pub | `nav2_msgs/CostmapFilterInfo` | `keepout_zone_publisher` | Keepout filter info for Nav2 (type=0) |
| `/speed_filter_info` | pub | `nav2_msgs/CostmapFilterInfo` | `keepout_zone_publisher` | Speed filter info for Nav2 (type=1) |
| `/keepout_filter_mask` | pub | `nav_msgs/OccupancyGrid` | `keepout_zone_publisher` | 0=free, 100=keepout rasterized from zone DB |
| `/speed_filter_mask` | pub | `nav_msgs/OccupancyGrid` | `keepout_zone_publisher` | 1–100 speed percent rasterized from zone DB |
| `/nav2_filter_bridge/bridge_ready` | pub | `std_msgs/Bool` | `keepout_zone_publisher` | Signals filter bridge readiness to safety_controller |
| `/scan_combined` | pub | `sensor_msgs/LaserScan` | `scan_merger` (tools) | 360° merged scan in base_link frame |
| `/scan_combined_cloud` | pub | `sensor_msgs/PointCloud2` | `scan_merger` (tools) | PointCloud2 form of merged scan |
| `/auto_relocate` | service | `std_srvs/Trigger` | `auto_reloc` (tools) | Triggers CSM-based relocalization |

---

## Node Reference

### `control_mode_manager`

**Source:** `src/next_ros2ws_core/src/control_mode_manager.py`

**Purpose:** Single source of truth for the robot's current control mode. Owns the `/control_mode` topic and normalizes all mode requests including aliases. All other nodes that change behavior based on mode must subscribe to this topic rather than track mode internally.

**Key Parameters:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| (none beyond ROS built-ins) | — | Startup mode is hardcoded to `zones` |

**Topics Published:**

| Name | Type | QoS Notes |
|------|------|-----------|
| `/control_mode` | `std_msgs/String` | TRANSIENT_LOCAL, RELIABLE, depth=1 — late joiners receive current mode |

**Topics Subscribed:**

| Name | Type |
|------|------|
| `/control_mode` | `std_msgs/String` (same QoS — tracks external mode changes for internal state sync) |

**Services Provided:**

| Name | Type | Request → Response |
|------|------|--------------------|
| `/set_control_mode` | `SetControlMode` | `mode(string)` → `ok(bool), message(string)` |

**Valid Modes:**

| Mode | Aliases |
|------|---------|
| `manual` | — |
| `zones` | `auto`, `autonomous`, `nav` |
| `sequence` | — |
| `path` | — |

**Design Notes:**
- Uses TRANSIENT_LOCAL QoS so any node that starts after `control_mode_manager` receives the current mode on first subscription without waiting for the next publish cycle.
- Startup mode is `zones` — the robot is navigation-ready by default.

---

### `mode_switcher`

**Source:** `src/next_ros2ws_core/src/mode_switcher.py`

**Purpose:** Translates `/control_mode` changes into `twist_mux` lock states. Ensures the correct velocity source is active for each mode and that incompatible sources are locked out.

**Topics Published:**

| Name | Type | QoS Notes |
|------|------|-----------|
| `/twist_mux/locks/navigation` | `std_msgs/Bool` | default |
| `/twist_mux/locks/tracker` | `std_msgs/Bool` | default |
| `/twist_mux/locks/joystick` | `std_msgs/Bool` | default |

**Topics Subscribed:**

| Name | Type |
|------|------|
| `/control_mode` | `std_msgs/String` (TRANSIENT_LOCAL — receives current mode at startup) |

**Lock Policy by Mode:**

| Mode | navigation lock | tracker lock | joystick lock |
|------|-----------------|--------------|---------------|
| `manual` | True (blocked) | False | False |
| `zones` | False | False | False |
| `path` | False | False | False |
| `sequence` | False | False | False |

**Design Notes:**
- Only `manual` mode locks the navigation slot. All autonomous modes leave navigation free — locking it would block Nav2 and produce "Failed to make progress" aborts.
- Safe startup default before first `/control_mode` message is `zones`.

---

### `safety_controller`

**Source:** `src/next_ros2ws_core/src/safety_controller.py`

**Purpose:** Hardware safety gate that intercepts all velocity commands from upstream twist_mux and either passes, scales, or zeroes them based on E-STOP state, localization confidence, and obstacle proximity. It is the sole writer to the hardware command topic.

**Key Parameters:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `cmd_vel_output_topic` | `/wheel_controller/cmd_vel_unstamped` | Hardware command output |
| `cmd_vel_input_topic` | `/cmd_vel_mux_out` | Upstream mux output |
| `autonomous_critical_zone_m` | `0.22` | Obstacle stop distance in autonomous mode |
| `manual_critical_zone_m` | `0.05` | Obstacle stop distance in manual mode |
| `obstacle_hard_stop_distance_m` | `0.35` | Hard stop regardless of TTC |
| `ttc_stop_sec` | `0.9` | Time-to-collision threshold for stop |
| `ttc_warn_sec` | `1.6` | Time-to-collision threshold for warning |
| `obstacle_slowdown_min_scale` | `0.25` | Minimum velocity scale factor during slowdown |
| `obstacle_slowdown_distance_buffer_m` | `0.25` | Distance margin for slowdown region |
| `obstacle_slowdown_ttc_buffer_sec` | `0.7` | TTC margin for slowdown region |
| `confidence_threshold` | `10.0` | Localization confidence stop threshold |
| `confidence_resume_threshold` | `11.0` | Localization confidence resume threshold |
| `localization_zero_stop_epsilon` | `0.0` | Only stop at true zero confidence |
| `distance_safety_enabled` | `True` | Master switch for obstacle gating |
| `manual_override_on_startup` | `False` | Start with obstacle/localization gating disabled |
| `obstacle_cloud_topic` | `/scan_combined_cloud` | Preferred obstacle point cloud source |
| `robot_base_frame` | `base_link` | Robot base frame for TF lookups |

**Topics Published:**

| Name | Type | QoS Notes |
|------|------|-----------|
| `/wheel_controller/cmd_vel_unstamped` | `geometry_msgs/Twist` | Gated hardware output — sole writer |
| `/set_estop` | `std_msgs/Bool` | depth=10, 10 Hz timer |
| `/safety/localization_invalid` | `std_msgs/Bool` | depth=10 |
| `/safety/obstacle_stop_active` | `std_msgs/Bool` | depth=10 |
| `/safety/override_active` | `std_msgs/Bool` | depth=10 |
| `/safety/nav2_keepout_active` | `std_msgs/Bool` | TRANSIENT_LOCAL, RELIABLE, depth=1 |
| `/safety/nav2_keepout_direction` | `std_msgs/String` | TRANSIENT_LOCAL, RELIABLE, depth=1 |
| `/safety/nav2_speed_limit_percent` | `std_msgs/UInt8` | TRANSIENT_LOCAL, RELIABLE, depth=1 |
| `/safety/debug_markers` | `visualization_msgs/MarkerArray` | depth=10 |

**Topics Subscribed:**

| Name | Type |
|------|------|
| `/cmd_vel_mux_out` | `geometry_msgs/Twist` (default QoS) |
| `/amcl_pose` | `geometry_msgs/PoseWithCovarianceStamped` (TRANSIENT_LOCAL, RELIABLE, depth=1) |
| `/scan_combined_cloud` | `sensor_msgs/PointCloud2` (BEST_EFFORT — matches lidar driver QoS) |
| `/scan` | `sensor_msgs/LaserScan` (BEST_EFFORT — front lidar fallback) |
| `/scan2` | `sensor_msgs/LaserScan` (BEST_EFFORT — rear lidar fallback) |
| `/control_mode` | `std_msgs/String` (TRANSIENT_LOCAL — mode-aware gating) |
| `/safety/nav2_filter_bridge_ready` | `std_msgs/Bool` (TRANSIENT_LOCAL) |

**Services Provided:**

| Name | Type | Request → Response |
|------|------|--------------------|
| `safety/emergency_stop` | `std_srvs/SetBool` | `data(bool)` → `success(bool), message(string)` |
| `safety/override` | `std_srvs/SetBool` | `data(bool)` → `success(bool), message(string)` |
| `safety/status` | `std_srvs/Trigger` | `→` `success(bool), message(string as JSON)` |
| `safety/clear_state` | `std_srvs/Trigger` | `→` `success(bool), message(string)` |

**Safety Priority (highest to lowest):**

1. **E-STOP** — human operator hard stop via `safety/emergency_stop` service or `/set_estop` topic
2. **Localization confidence** — stops if AMCL covariance indicates zero confidence
3. **Obstacle proximity / TTC** — stops or scales velocity based on LiDAR distance and time-to-collision

**Design Notes:**
- LiDAR drivers publish with BEST_EFFORT reliability. Subscribing with RELIABLE (rclpy default) would cause QoS incompatibility and leave this node obstacle-blind. All scan subscriptions use explicit BEST_EFFORT QoS.
- The controller runs a 10 Hz safety timer — velocity is actively re-evaluated and zeroed even if no new command arrives.
- `/wheel_controller/cmd_vel_unstamped` must have exactly one publisher in the system. No other node should publish there.

---

### `zone_manager`

**Source:** `src/next_ros2ws_core/src/zone_manager.py`

**Purpose:** Central authority for zone and path definitions. Provides all CRUD services for zones, paths, and layouts. Executes private navigation goals forwarded from `navigation_arbitrator`, including shelf insertion coordination using the `next2_shelf_simple` docking library.

**Key Parameters:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `zone_position_tolerance` | `0.10` | Arrival position tolerance in meters |
| `zone_arrival_footprint_polygon` | `0.40m front box` | Arrival detection footprint |
| `default_max_speed` | `0.80` | Default navigation speed cap in m/s |
| `robot_namespace` | `""` | Optional namespace prefix for all endpoints |
| `db_path` | `~/DB/robot_data.db` | SQLite database path |

**Topics Subscribed:**

| Name | Type |
|------|------|
| `/goal_pose` | `geometry_msgs/PoseStamped` |
| `/shelf/status_json` | `std_msgs/String` (JSON payload — not a custom message type) |
| `/set_estop` | `std_msgs/Bool` |
| `/safety/obstacle_stop_active` | `std_msgs/Bool` |
| `/safety/override_active` | `std_msgs/Bool` |

**Services Provided:**

| Name | Type | Request → Response |
|------|------|--------------------|
| `/save_zone` | `SaveZone` | `name(string)` → `ok(bool), message(string)` |
| `/delete_zone` | `DeleteZone` | `name(string)` → `ok(bool), message(string)` |
| `/update_zone_params` | `UpdateZoneParams` | `name, type, speed, action, charge_duration` → `ok, message` |
| `/reorder_zones` | `ReorderZones` | `zone_names[](string)` → `ok(bool), message(string)` |
| `/get_zones` | `GetZones` | `→` `success(bool), zones[](Zone), message(string)` |
| `/save_path` | `SavePath` | `name(string), x_coords[], y_coords[]` → `ok, message` |
| `/delete_path` | `DeletePath` | `name(string)` → `ok(bool), message(string)` |
| `/get_paths` | `GetPaths` | `→` `success(bool), paths[](Path), message(string)` |
| `/save_layout` | `SaveLayout` | `name(string), description(string)` → `ok, message` |
| `/load_layout` | `LoadLayout` | `name(string)` → `ok(bool), message(string)` |
| `/delete_layout` | `DeleteLayout` | `name(string)` → `ok(bool), message(string)` |
| `/get_layouts` | `GetLayouts` | `→` `success(bool), layouts[](Layout), message(string)` |
| `/set_max_speed` | `SetMaxSpeed` | `speed(float32)` → `ok(bool), message(string)` |
| `/set_safety_override` | `SetSafetyOverride` | `override_active(bool)` → `ok(bool), message(string)` |
| `/navigate_to_goal_pose` | `std_srvs/Trigger` | `→` `success(bool), message(string)` |

**Action Servers (Private):**

| Name | Type | Notes |
|------|------|-------|
| `/zone_manager/go_to_zone` | `GoToZone` | Only `navigation_arbitrator` should send goals here |
| `/zone_manager/zone_follow_path` | `FollowPath` | Only `navigation_arbitrator` should send goals here |

**Service Calls Made:**

| Name | Type | Purpose |
|------|------|---------|
| `/safety/override` | `std_srvs/SetBool` | Delegates from `/set_safety_override` |
| `/shelf/set_enabled` | `std_srvs/SetBool` | Enables/disables shelf detection |
| `/shelf/commit` | `std_srvs/Trigger` | Commits shelf docking |
| `/controller_server/set_motion_intent` | `SetMotionIntent` | Configures Nav2 controller motion parameters (this is a custom service, NOT a Nav2 action) |
| `/controller_server/set_parameters` | `rcl_interfaces/SetParameters` | Runtime parameter updates to Nav2 controller |
| `/safety_controller/set_parameters` | `rcl_interfaces/SetParameters` | Adjusts safety profile during docking |
| `/bt_navigator/get_state` | `lifecycle_msgs/GetState` | Checks Nav2 lifecycle state |
| `/bt_navigator/change_state` | `lifecycle_msgs/ChangeState` | Manages Nav2 lifecycle transitions |

**Design Notes:**
- Zone CRUD operations write to SQLite via `DatabaseManager`. Changes are immediately visible to `keepout_zone_publisher` on its next poll cycle — no Nav2 restart needed.
- The `__goal_pose_handoff__` internal zone name is used to route `/goal_pose` messages through the same navigation path as named zone goals.

---

### `navigation_arbitrator`

**Source:** `src/next_ros2ws_core/src/navigation_arbitrator.py`

**Purpose:** Single ingress point for all public navigation goals. Prevents multiple callers from racing against `zone_manager` by serializing goals through a reservation/activation lock. Proxies feedback from `zone_manager`'s private servers back to public callers.

**Action Servers (Public):**

| Name | Type | Notes |
|------|------|-------|
| `/go_to_zone` | `GoToZone` | All callers — UI, mission_manager, external nodes |
| `/zone_follow_path` | `FollowPath` | All callers |

**Services Provided:**

| Name | Type | Request → Response |
|------|------|--------------------|
| `/arbitrator/request_goal` | `RequestNavigation` | See interface definition below |
| `/arbitrator/cancel_goal` | `CancelNavigation` | `requester(string), reason(string)` → `ok(bool), message(string)` |

**Action Clients (Private → zone_manager):**

| Name | Type |
|------|------|
| `/zone_manager/go_to_zone` | `GoToZone` |
| `/zone_manager/zone_follow_path` | `FollowPath` |

**Callback Groups:**

| Group | Used For | Why |
|-------|----------|-----|
| `ReentrantCallbackGroup` | Outbound action clients | Allows `execute_*` callbacks to await client futures without deadlocking |
| `MutuallyExclusiveCallbackGroup` | Inbound action servers (one per server) | Matches `zone_manager`'s serialization semantics |
| `MutuallyExclusiveCallbackGroup` | Service callbacks | Prevents concurrent service handling |

**Design Notes:**
- State machine: `_reserved_request` (goal accepted but not yet executing) → `_active_request` (executing with downstream goal handle). Only one request can exist in either state at a time.
- Cancel forwarding: when a public action goal is canceled, the arbitrator forwards the cancel to `zone_manager`'s private action server and waits for confirmation before reporting cancellation.

---

### `mission_manager`

**Source:** `src/next_ros2ws_core/src/mission_manager.py`

**Purpose:** Executes zone sequence missions. Iterates through a list of zone names by sending `GoToZone` actions via `navigation_arbitrator`. Handles zone stop actions (charge, shelf, wait), persists mission state to SQLite for resume after restart, and monitors E-STOP to interrupt missions safely.

**Key Parameters:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `db_path` | `~/DB/robot_data.db` | SQLite database for mission state persistence |
| `mission_state_file` | `~/mission_state.yaml` | Legacy YAML fallback (migration only) |
| `zone_stop_timer_default_s` | `0.0` | Default pause at each zone in seconds |
| `zone_action_timeout_s` | `45.0` | Timeout for zone action completion |
| `zone_action_poll_hz` | `10.0` | Polling rate for zone action status |
| `shelf_detection_timeout_s` | `30.0` | Timeout for shelf detection |
| `shelf_detection_stable_hold_s` | `3.0` | Required stable detection duration |
| `robot_namespace` | `""` | Optional namespace prefix |

**Topics Published:**

| Name | Type | Notes |
|------|------|-------|
| `/cmd_vel_tracker` | `geometry_msgs/Twist` | Shelf nudge micro-commands during sequence |

**Topics Subscribed:**

| Name | Type |
|------|------|
| `/set_estop` | `std_msgs/Bool` |
| `/shelf/status_json` | `std_msgs/String` (JSON) |
| `/lift/status` | `std_msgs/Int32` |

**Services Provided:**

| Name | Type | Request → Response |
|------|------|--------------------|
| `/mission/start_sequence` | `StartSequence` | `zones[](string)` → `ok(bool), message(string)` |
| `/mission/stop_sequence` | `StopSequence` | `→` `ok(bool), message(string)` |
| `/mission/sequence_status` | `GetSequenceStatus` | `→` `ok, active, current_index, total_zones, current_zone, message` |
| `/mission/status` | `GetMissionStatus` | `→` `ok, active, paused, state, type, data[], progress, interrupted_by, message` |
| `/mission/resume` | `ResumeMission` | `→` `ok(bool), type(string), message(string)` |
| `/mission/clear` | `ClearMissionState` | `→` `ok(bool), message(string)` |

**Action Clients:**

| Name | Type | Notes |
|------|------|-------|
| `/go_to_zone` | `GoToZone` | Calls through `navigation_arbitrator` public endpoint |

**Service Calls Made:**

| Name | Type |
|------|------|
| `/shelf/set_enabled` | `std_srvs/SetBool` |
| `/shelf/commit` | `std_srvs/Trigger` |
| `/{shelf_detector_node}/set_parameters` | `rcl_interfaces/SetParameters` |
| `/safety_controller/set_parameters` | `rcl_interfaces/SetParameters` |

**Mission States:**

| State | Meaning |
|-------|---------|
| `IDLE` | No active mission |
| `RUNNING` | Sequence executing |
| `PAUSED` | Temporarily halted (e.g., waiting for shelf) |
| `INTERRUPTED` | Stopped by E-STOP or error; resumable |
| `COMPLETED` | All zones visited successfully |

**Design Notes:**
- Mission state is persisted to SQLite after every transition. If the robot restarts mid-mission, `/mission/resume` reloads state and continues from the last incomplete zone.
- Legacy `~/mission_state.yaml` is migrated to SQLite on first run if present.

---

### `stack_manager`

**Source:** `src/next_ros2ws_core/src/stack_manager.py`

**Purpose:** Lifecycle manager for external ROS 2 subprocesses. Spawns and monitors `ros2 launch` processes for Nav2 navigation and SLAM as isolated subprocesses, preventing their lifecycle from blocking the core system.

**Key Parameters:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `NEXT_BRINGUP_PACKAGE` env var | `ugv_bringup` | Override bringup package name |
| `NEXT_ROBOT_PACKAGE` env var | — | Alternative package name |

**Services Provided:**

| Name | Type | Request → Response |
|------|------|--------------------|
| `/stack/set_mode` | `SetStackMode` | `mode(string: nav\|slam\|stop)` → `ok(bool), message(string)` |
| `/stack/status` | `std_srvs/Trigger` | `→` `success(bool), message(JSON string)` |
| `/stack/shutdown` | `std_srvs/Trigger` | `→` `success(bool), message(string)` |

**Service Calls Made:**

| Name | Type |
|------|------|
| `/lifecycle_manager_navigation/manage_nodes` | `nav2_msgs/ManageLifecycleNodes` |

**Design Notes:**
- An owner lock file at `{log_dir}/owner.lock` prevents concurrent mode switches.
- Subprocess health is monitored by polling the Nav2 lifecycle manager. If the subprocess exits unexpectedly, `stack_manager` logs the failure and marks mode as `stop`.

---

### `map_manager`

**Source:** `src/next_ros2ws_core/src/map_manager.py`

**Purpose:** Centralized map storage and activation. Receives uploaded PGM+YAML pairs, stores them in the canonical `maps/` directory, and updates `config/active_map_config.yaml` when the active map changes.

**Key Parameters:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `NEXT_UI_ROOT` env var | auto-detected | Workspace root for maps/ and config/ directories |

**Services Provided:**

| Name | Type | Request → Response |
|------|------|--------------------|
| `/map_manager/upload_map` | `UploadMap` | `map_name, yaml_content, pgm_base64` → `success, message, map_path` |
| `/map_manager/set_active_map` | `SetActiveMap` | `map_yaml_path` → `success, message` |
| `/map_manager/get_active_map` | `GetActiveMap` | `→` `success, map_yaml_path, message` |

**Map YAML Keys Used:**

| Key | Type | Purpose |
|-----|------|---------|
| `image` | string | Path to PGM file |
| `origin` | `[x, y, theta]` | Map origin in meters |
| `resolution` | float | Meters per pixel |
| `negate` | int | Invert free/occupied |
| `occupied_thresh` | float | Occupancy threshold |
| `free_thresh` | float | Free space threshold |
| `next_dotted_truth` | string | Path to dotted-truth overlay map |

**Design Notes:**
- Workspace root is resolved by searching for a `maps/` + `config/` directory pair, with preference for the source workspace over the installed share.
- `ensure_dotted_truth_map()` is called on upload to generate the dotted-truth overlay if not already present.

---

### `map_layer_manager`

**Source:** `src/next_ros2ws_core/src/map_layer_manager.py`

**Purpose:** Manages named annotation layers overlaid on the warehouse map. Stores GeoJSON-style objects per layer in SQLite. Layers are used by the UI for visualization and can drive operational logic (e.g., no-go zones).

**Valid Layer Names:**

`no_go_zones`, `restricted`, `slow_zones`, `locate_config`, `reflector`, `tag_area`, `do_area`, `di_area`, `clean_area`, `description_area`

**Services Provided:**

| Name | Type | Request → Response |
|------|------|--------------------|
| `/map_layers/get` | `GetMapLayers` | `→` `success, message, layers_json(string)` |
| `/map_layers/add` | `AddMapLayerObject` | `layer(string), object_json(string)` → `ok, message, object_id, layers_json` |
| `/map_layers/delete` | `DeleteMapLayerObject` | `layer(string), object_id(string)` → `ok, message, layers_json` |
| `/map_layers/clear` | `ClearMapLayer` | `layer(string)` → `ok, message, layers_json` |

---

### `map_editor_manager`

**Source:** `src/next_ros2ws_core/src/map_editor_manager.py`

**Purpose:** Provides server-side map editing capabilities. Maintains an in-memory editor buffer loaded from the active map, accepts image-level edits (painting free/occupied cells), and can export or overwrite the persistent map file.

**Services Provided:**

| Name | Type | Request → Response |
|------|------|--------------------|
| `/map_editor/preview` | `GetEditorMapPreview` | `→` `ok, message, image(base64), width, height, resolution, origin[], map_yaml_path` |
| `/map_editor/overwrite` | `OverwriteEditorMap` | `image(base64), origin(float64[])` → `ok, message` |
| `/map_editor/save_current` | `SaveCurrentMap` | `→` `ok, message, map_yaml_path, map_image_path` |
| `/map_editor/reload` | `ReloadEditorMap` | `→` `ok, message, image(base64), width, height, resolution, origin[], map_yaml_path` |
| `/map_editor/export` | `ExportEditorMap` | `map_name(string)` → `ok, message, map_yaml_path, map_image_path` |

---

### `settings_manager`

**Source:** `src/next_ros2ws_core/src/settings_manager.py`

**Purpose:** Persists UI topic mapping overrides. Stores which topics the UI subscribes to for battery, speed, localization, pose, map, and command velocity display. Merges user overrides with canonical defaults from `topic_catalog.py`.

**Services Provided:**

| Name | Type | Request → Response |
|------|------|--------------------|
| `/settings/get_mappings` | `GetUiMappings` | `→` `ok, message, mappings_json(string)` |
| `/settings/save_mappings` | `SaveUiMappings` | `mappings_json(string), confirmed(bool)` → `ok, message, require_confirmation(bool)` |

---

### `keepout_zone_publisher`

**Source:** `src/next_ros2ws_core/src/keepout_zone_publisher.py` (node class: `ZonePublisher`)

**Purpose:** Generates Nav2 costmap filter masks dynamically from the zone database. Zones of type `keepout` become blocked cells; zones with a speed parameter become speed-limit cells. Republishes at a configurable rate so zone DB changes take effect without restarting Nav2.

**Key Parameters:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `db_path` | `~/DB/robot_data.db` | Zone source database |
| `enable_speed_filter` | `True` | Publish speed filter mask |
| `max_speed_mps` | `0.30` | Reference maximum speed for percentage conversion |
| `publish_rate_hz` | `1.0` | Mask republish rate |
| `dynamic_safety_filters_enabled` | `True` | Enable dynamic robot footprint exclusion |
| `robot_base_frame` | `base_footprint` | Frame for dynamic exclusion |
| `dynamic_keepout_radius_m` | `0.35` | Robot radius for self-exclusion |
| `dynamic_keepout_front_offset_m` | `0.55` | Forward exclusion offset |
| `dynamic_keepout_rear_offset_m` | `0.55` | Rear exclusion offset |

**Topics Published:**

| Name | Type | Notes |
|------|------|-------|
| `/costmap_filter_info` | `nav2_msgs/CostmapFilterInfo` | Keepout type (type=0) |
| `/speed_filter_info` | `nav2_msgs/CostmapFilterInfo` | Speed limit type (type=1) |
| `/keepout_filter_mask` | `nav_msgs/OccupancyGrid` | 0=free, 100=keepout |
| `/speed_filter_mask` | `nav_msgs/OccupancyGrid` | 1–100 speed percentage |
| `/nav2_filter_bridge/bridge_ready` | `std_msgs/Bool` | Signals filter readiness |

**Topics Subscribed:**

| Name | Type |
|------|------|
| `/map` | `nav_msgs/OccupancyGrid` (source map for mask sizing) |

**Design Notes:**
- Zone changes committed to the SQLite database are picked up on the next `publish_rate_hz` cycle. No Nav2 costmap restart is needed.
- The node matches mask dimensions, resolution, and origin exactly to the incoming `/map` to ensure pixel-accurate keepout regions.

---

### `velocity_smoother` (Nav2)

**Source:** `nav2_velocity_smoother`

**Purpose:** Shapes linear and angular velocity commands to respect acceleration and jerk limits. In this system, it also acts as a dynamic speed governor controlled by `zone_manager`.

**Key Parameters (from `nav2_params.yaml`):**

| Parameter | Value | Description |
|-----------|-------|-------------|
| `smoothing_frequency` | `20.0` | Output command rate |
| `max_velocity` | `[1.5, 0.0, 1.5]` | Global ceiling |
| `max_accel` | `[1.0, 0.0, 1.5]` | Forward acceleration limit |
| `max_decel` | `[-1.5, 0.0, -1.5]` | Hard braking limit |

**Services Subscribed (by zone_manager):**

| Name | Type | Purpose |
|------|------|---------|
| `/velocity_smoother/set_parameters` | `rcl_interfaces/SetParameters` | `zone_manager` pushes `max_velocity` updates here when entering speed-limited zones. |

---

### `next_ros2ws_pgv` (Package)

**Purpose:** High-precision localization using floor-mounted Matrix Tags. Corrects AMCL drift by providing absolute pose updates whenever a tag is detected.

#### `pgv_reader`
- **Role:** RS-485 driver for the P+F R3138 reader.
- **Topics:** `/pgv/pose`, `/pgv/tag`, `/pgv/code_detected`.

#### `pgv_localizer`
- **Role:** Translates raw camera-relative tag detections into map-frame robot poses.
- **Topics:** `/pgv/corrected_pose`, `/initialpose`.
- **Logic:** Looks up detected tag ID in `tag_map.yaml`, applies `base_link -> pgv_link` extrinsic transform, and publishes a `PoseWithCovarianceStamped`.

#### `tag_map_server`
- **Role:** Publishes visualization markers for all known tags in the map.
- **Topics:** `/pgv/tag_markers` (`MarkerArray`).

#### `pgv_diagnostics`
- **Role:** Reports hardware and localization health to `/diagnostics`.
- **Checks:** Serial port connectivity, stale readings, unknown tag IDs.

---

### `scan_merger` (Tools)

**Package:** `next_ros2ws_tools`

**Purpose:** Merges two LiDAR scans (`/scan` front and `/scan2` rear) into a single 360° merged scan in the `base_link` frame. Outputs both a `LaserScan` and a `PointCloud2` form. Uses approximate time synchronization with a 0.04s window and falls back to partial (single-lidar) output if one scan is stale.

**Topics Published:**

| Name | Type | Notes |
|------|------|-------|
| `/scan_combined` | `sensor_msgs/LaserScan` | 360° merged in base_link |
| `/scan_combined_cloud` | `sensor_msgs/PointCloud2` | PointCloud2 form of merged scan |

**Topics Subscribed:**

| Name | Type |
|------|------|
| `/scan` | `sensor_msgs/LaserScan` (front lidar) |
| `/scan2` | `sensor_msgs/LaserScan` (rear lidar) |

**Design Notes:**
- Applies TF projection to map each scan into `base_link` before merging.
- Beam footprint interpolation fills gaps between scan points at range boundaries.
- Single-lidar fallback prevents complete obstacle blindness during one lidar failure.

---

### `auto_reloc` (Tools)

**Purpose:** CSM (Correlation Scan Matching)-based relocalization. Accumulates a bundle of 6 scans over a 1.2-second window and runs scan matching against the current map to produce a corrected initial pose estimate. Supports dual-lidar no-spin startup for environments where rotation-based relocalization is impractical.

**Services Provided:**

| Name | Type |
|------|------|
| `/auto_relocate` | `std_srvs/Trigger` |

---

## Communication Flow: Zone Navigation Request

The following diagram shows the full message flow for a single `GoToZone` request initiated from the UI or mission manager.

```mermaid
sequenceDiagram
    participant Caller as UI / mission_manager
    participant Arb as navigation_arbitrator<br/>/go_to_zone
    participant ZM as zone_manager<br/>/zone_manager/go_to_zone
    participant Nav2 as Nav2 BT Navigator
    participant SC as safety_controller

    Caller->>Arb: GoToZone.Goal{name: "zone_A"}
    Note over Arb: _reserve_request() → ACCEPT
    Arb->>ZM: GoToZone.Goal{name: "zone_A"} (private)
    Note over ZM: Looks up zone position in SQLite DB
    ZM->>Nav2: NavigateToPose goal
    loop Navigation loop
        Nav2-->>ZM: feedback (distance remaining)
        ZM-->>Arb: GoToZone.Feedback{progress, status}
        Arb-->>Caller: GoToZone.Feedback (proxied)
        SC->>SC: Evaluate /cmd_vel_mux_out<br/>against obstacle/E-STOP state
        SC->>SC: Publish gated cmd to /wheel_controller/cmd_vel_unstamped
    end
    Nav2-->>ZM: NavigateToPose result
    ZM-->>Arb: GoToZone.Result{success, message}
    Arb-->>Caller: GoToZone.Result (proxied)
    Note over Arb: _clear_request() → IDLE
```

### Mode and Lock Side-Channel

```mermaid
graph TD
    CMM[control_mode_manager] -->|/control_mode TRANSIENT_LOCAL| MS[mode_switcher]
    CMM -->|/control_mode| SC[safety_controller]
    MS -->|/twist_mux/locks/navigation| TM[twist_mux]
    TM -->|/cmd_vel_mux_out| SC
    SC -->|/wheel_controller/cmd_vel_unstamped| HW[Wheel Controller Hardware]
```

### Zone DB → Nav2 Costmap Live Update

```mermaid
graph LR
    ZM[zone_manager] -->|SQLite write| DB[(robot_data.db)]
    KZP[keepout_zone_publisher] -->|SQLite read, 1 Hz| DB
    KZP -->|/keepout_filter_mask| Nav2C[Nav2 Global/Local Costmap]
    KZP -->|/speed_filter_mask| Nav2C
    KZP -->|/nav2_filter_bridge/bridge_ready| SC[safety_controller]
```

---

## Interface Definitions

### Actions

#### `GoToZone.action`

```
# Goal
string name              # Named zone to navigate to

---
# Result
bool success             # True if robot arrived at zone
string message           # Human-readable outcome description

---
# Feedback
float32 progress         # 0.0–1.0 normalized progress estimate
string status            # Current navigation phase description
```

#### `FollowPath.action`

```
# Goal
geometry_msgs/PoseStamped[] waypoints          # Ordered waypoint poses
string[] zone_names                             # Parallel: zone name at each waypoint (empty = no action)
bool[] shelf_checks                             # Parallel: enable shelf detection/docking at this waypoint
bool[] segment_bidirectional                    # Parallel: allow reverse along segment arriving at this waypoint
string path_mode_selected_path                  # Path graph context: selected path name (empty = legacy mode)
string path_mode_destination_poi                # Path graph context: destination POI name
string path_mode_start_poi                      # Path graph context: start POI name

---
# Result
bool success             # True if all waypoints completed
string message           # Outcome description
uint32 completed         # Number of waypoints successfully completed

---
# Feedback
uint32 current_index     # Index of waypoint currently being navigated to
uint32 total             # Total waypoint count
string status            # Current phase description
```

### Messages

#### `Zone.msg`

```
string name                           # Unique zone identifier
geometry_msgs/Point position          # Zone center in map frame (x, y, z)
geometry_msgs/Quaternion orientation  # Zone heading
string frame_id                       # Coordinate frame (typically "map")
string type                           # Zone type: "standard", "keepout", "speed", "charge", etc.
float32 speed                         # Speed override for this zone (m/s); 0 = use global default
string action                         # Action ID to execute on arrival (empty = no action)
float32 charge_duration               # Charge dwell time in seconds (only for charge type)
```

#### `Path.msg`

```
string name                           # Unique path identifier
string frame_id                       # Coordinate frame (typically "map")
geometry_msgs/Point[] points          # Ordered path waypoints
```

#### `Layout.msg`

```
string name                                    # Layout snapshot name
string description                             # Human-readable description
string map_path                                # Map YAML path this layout was saved for
next_ros2ws_interfaces/Zone[] zones            # Zones at time of save
next_ros2ws_interfaces/Path[] paths            # Paths at time of save
```

#### `MotionIntentStatus.msg`

```
uint64 intent_id         # Unique ID assigned when intent was accepted
bool active              # True while intent is governing motion
string source            # Node that set this intent
string mode              # Intent mode name
string state             # Current execution state
string limiting_factor   # What is currently limiting motion (e.g., "obstacle", "tolerance")
float32 target_error     # Remaining distance/angle error to target
float32 cmd_v            # Current commanded linear velocity
float32 cmd_w            # Current commanded angular velocity
```

### Services (Selected Key Interfaces)

#### `SetControlMode.srv`

```
string mode              # Target mode: "manual", "zones", "sequence", "path"
                         # Aliases accepted: "auto" → "zones", "autonomous" → "zones", "nav" → "zones"
---
bool ok
string message
```

#### `SetMotionIntent.srv`

```
string mode                              # Intent mode: "navigate", "dock", "idle", etc.
geometry_msgs/PoseStamped target_pose    # Target pose for this intent
float32 max_linear_speed                 # Maximum linear speed cap
float32 max_angular_speed                # Maximum angular speed cap
float32 xy_tolerance                     # Arrival position tolerance (m)
float32 yaw_tolerance                    # Arrival heading tolerance (rad)
float32 timeout_sec                      # Intent expiry timeout
string source                            # Caller identifier
---
bool accepted                            # True if intent was accepted and is now governing
uint64 intent_id                         # Assigned intent ID for tracking
string message
```

**Note:** This is a custom ROS 2 service (`/controller_server/set_motion_intent`), not a Nav2 action. `zone_manager` calls this service to configure navigation parameters before sending goals to Nav2.

#### `RequestNavigation.srv`

```
string requester                         # Caller identifier (for logging)
string goal_type                         # "go_to_zone" or "follow_path"
string goal_name                         # Zone name (for go_to_zone)
geometry_msgs/PoseStamped[] waypoints    # Waypoints (for follow_path)
string[] zone_names                      # Parallel zone names (for follow_path)
bool[] shelf_checks                      # Parallel shelf check flags (for follow_path)
bool[] segment_bidirectional             # Parallel bidirectional flags (for follow_path)
string path_mode_selected_path           # Path graph context
string path_mode_destination_poi
string path_mode_start_poi
---
bool ok
string message
```

#### `GetMissionStatus.srv`

```
---
bool ok
bool active                              # True if a mission is currently running
bool paused                              # True if mission is paused
string state                             # Mission state: IDLE/RUNNING/PAUSED/INTERRUPTED/COMPLETED
string type                              # Mission type (e.g., "sequence")
string[] data                            # Mission-type-specific data fields
int32 progress                           # 0–100 progress percentage
string interrupted_by                    # What caused interruption (e.g., "estop")
string message
```

#### `SetStackMode.srv`

```
string mode              # "nav" = launch Nav2, "slam" = launch SLAM, "stop" = shutdown both
---
bool ok
string message
```

#### `StartSequence.srv`

```
string[] zones           # Ordered list of zone names to visit
---
bool ok
string message
```

#### `SaveUiMappings.srv`

```
string mappings_json     # JSON object of topic mapping overrides
bool confirmed           # If false and changes require confirmation, server returns require_confirmation=true
---
bool ok
string message
bool require_confirmation  # True if caller must re-send with confirmed=true to apply changes
```

---

## Undocumented Behaviors (Verified from Source)

The following behaviors are not obvious from interface names alone but are verified directly from source code.

### `/control_mode` uses TRANSIENT_LOCAL QoS

`control_mode_manager`, `safety_controller`, and `mode_switcher` all declare the `/control_mode` subscription with `DurabilityPolicy.TRANSIENT_LOCAL`. Any node that starts after `control_mode_manager` has published will receive the current mode immediately on subscription. Nodes that subscribe with a different QoS policy (e.g., default volatile) will not receive the retained message and will start with stale or empty mode state.

### Mode Aliases are Normalized Before Publishing

The strings `"auto"`, `"autonomous"`, and `"nav"` are all silently mapped to `"zones"` by both `control_mode_manager` and `mode_switcher` before any downstream logic runs. The canonical value stored on the topic and in internal state is always `"zones"`. External code that publishes `"auto"` directly to `/control_mode` without going through `/set_control_mode` will work but is fragile — prefer using the service.

### `/controller_server/set_motion_intent` is a Service, Not a Nav2 Action

`zone_manager` calls `/controller_server/set_motion_intent` using a custom `SetMotionIntent` service call. This is not the standard Nav2 `NavigateToPose` action and is not part of the ROS 2 Nav2 API. It is a custom service defined in `next_ros2ws_interfaces/srv/SetMotionIntent.srv` that configures the motion controller parameters before navigation.

### Shelf Status Uses `std_msgs/String` with JSON Payload

The `/shelf/status_json` topic carries a plain `std_msgs/String` message where `data` is a JSON-encoded object. There is no custom shelf status message type. Consumers must parse the string as JSON. This applies to both `zone_manager` and `mission_manager` which subscribe to this topic.

### Zone Changes Affect Nav2 Costmap Without Restart

`keepout_zone_publisher` polls the SQLite database at `publish_rate_hz` (default 1 Hz) and re-rasterizes all zone masks on every cycle. When a zone is saved, deleted, or updated via `zone_manager`'s services, the Nav2 costmap will reflect the change within one second. No `ros2 lifecycle` transitions, service calls, or process restarts are needed.

### Safety Controller LiDAR QoS Must Be BEST_EFFORT

LiDAR drivers in this stack publish `/scan` and `/scan2` with `BEST_EFFORT` reliability. The `safety_controller` subscribes to all scan topics using an explicit `_SENSOR_QOS` profile with `ReliabilityPolicy.BEST_EFFORT`. If a consumer subscribes to these topics with the rclpy default `RELIABLE` QoS, the QoS mismatch will silently prevent any messages from being received — leaving the consumer obstacle-blind with no error message.

### `navigation_arbitrator` Private Endpoint Names

The arbitrator's private action clients connect to `/zone_manager/go_to_zone` and `/zone_manager/zone_follow_path`. These are **different names** from the public endpoints `/go_to_zone` and `/zone_follow_path`. Code that bypasses the arbitrator and calls the `zone_manager` private endpoints directly will corrupt the arbitrator's serialization state, potentially leaving it permanently locked in `_active_request` mode.

### `mode_switcher` Lock Policy: Only `manual` Locks Navigation

Despite having three lock slots, only `manual` mode sets any lock (it locks `navigation`). All autonomous modes (`zones`, `path`, `sequence`) leave all locks at `False`. This is intentional: locking the navigation slot in autonomous mode would prevent Nav2 from publishing to twist_mux, causing "Failed to make progress" failures. The joystick slot is never locked by `mode_switcher` — joystick input is always available for emergency manual override at the hardware level.

---

## Topic Catalog Reference

The canonical endpoint names are defined in `src/next_ros2ws_core/src/topic_catalog.py` under `DEFAULT_TOPICS`. Any deployment-specific overrides (robot namespacing, remapped topics) should be applied through the `robot_namespace` parameter or via `topic_catalog.merge_topic_overrides()`. The `settings_manager` node persists UI-side overrides through the same mechanism.

The `ui_manual_cmd_vel_publish` key is sanitized: if any configuration tries to set it to `/wheel_controller/cmd_vel_unstamped` or `/diff_cont/cmd_vel_unstamped`, the sanitizer silently reverts it to the safe default (`/cmd_vel_joy`). This prevents the UI from becoming a direct hardware writer, which would bypass the `safety_controller`.

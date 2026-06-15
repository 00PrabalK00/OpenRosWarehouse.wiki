# Developer Manual: PGV Subsystems & Algorithms

<p align="center">
  <a href="Developer-Manual-Subsystems-AGV-Mode"><b>[ AGV Mode (AMCL) ]</b></a> | 
  <a href="Developer-Manual-Subsystems-PGV-Mode"><b>[ PGV Mode (Matrix Tags) ]</b></a>
</p>

Part of the [Developers Guide](Developers-Guide).

### 10.6 PGV Localization Subsystem

Main files:
- `src/next_ros2ws_pgv/src/pgv_reader.py`
- `src/next_ros2ws_pgv/src/pgv_localizer.py`
- `src/next_ros2ws_pgv/config/tag_map.yaml`
- `src/next_ros2ws_pgv/config/pgv_localization.yaml`

#### 10.6.1 Localization Flow & Internal Algorithms

```mermaid
graph TD
    HW[P+F R3138 Reader] -->|RS-485| Reader[pgv_reader]
    Reader -->|/pgv/pose| Localizer[pgv_localizer]
    Reader -->|/pgv/tag| Localizer
    Map[tag_map.yaml] --> Localizer
    Localizer -->|/initialpose| AMCL[Nav2 AMCL]
    Localizer -->|/pgv/corrected_pose| UI[Web UI Visualization]
```

**Algorithm Details inside `pgv_localizer`:**
1. **Dead Reckoning Tracking:** The localizer subscribes to `/odom` to track how far the robot has moved since the last valid Matrix Tag was seen (`_dist_since_tag`). If `odom_flip_180` is enabled (for controllers that integrate inverted heading), the localizer applies a $R(\pi)$ rotation to the full pose to recover the physical-frame translation before tracking distance.
2. **Heading Calculation (Yaw):** By default, the robot's absolute heading is NOT derived from the tag's map orientation. Instead, `use_pgv_angle_for_yaw` (default: True) uses the raw relative angle between the PGV camera and the tag matrix.
   - Formula: `robot_yaw = pgv_angle - pgv_camera_mount_yaw_deg`.
   - If the computed heading is exactly 180° off, `pgv_camera_mount_yaw_deg` can be adjusted.
3. **Data Gating & Rejection:** Readings are actively rejected if:
   - Tag ID is `0` (the reader reports 0 when it sees only colored tape or bare floor).
   - Tag ID is not found in the loaded `tag_map.yaml`.
   - The message timestamp age exceeds `max_reader_age_s` (default: 0.5s), preventing stale data jumps.
4. **EMA Smoothing:** The localizer applies an Exponential Moving Average to rapid, successive readings of the same tag to suppress high-frequency jitter before publishing the corrected `PoseWithCovarianceStamped`.

#### 10.6.2 Sign Verification Procedure

The PGV reader's orientation relative to the robot base must be verified to ensure the signs of X, Y, and Yaw readings match the `base_link` frame.

```bash
ros2 run next_ros2ws_pgv pgv_sign_test
```

1. **Forward (+X)**: Jog robot forward. `pgv/pose.position.x` should increase.
2. **Left (+Y)**: Jog robot left. `pgv/pose.position.y` should increase.
3. **CCW (+Yaw)**: Rotate robot counter-clockwise. `pgv/angle_deg` should increase.

**Rule:** If you flip one axis sign, you **must** also flip `pose_yaw_sign` to keep the 2D rotation group consistent. A lone yaw flip without a matching axis flip will result in computed poses jumping to garbage coordinates.

#### 10.6.3 Camera Mounting (Mechanical)

| Property | Value |
|
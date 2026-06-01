# User Manual: Settings & System Management

<p align="center">
  <b>How to safely manage robot parameters, network configurations, and UI preferences.</b>
</p>

<p align="center">
  <a href="User-Manual">
    <img src="https://img.shields.io/badge/Back%20to-User%20Manual-blue?style=for-the-badge">
  </a>
</p>

---

## 1. Access & Security

The OpenRosWarehouse platform utilizes a secure, role-based access model. 

### Roles
- **Viewer:** Can monitor the robot's status and view the map, but cannot issue movement commands or alter settings. Accessible directly via the `/user` route.
- **Editor:** Can issue navigation commands, edit the map, and modify basic settings.
- **Admin:** Has full control, including user management, network configuration, and hardware testing.

### User Management (Admin Only)
Administrators can manage access via the **System & Security** card in the Settings tab.
- Click **Add User** to create new credentials.
- Users are securely stored in the robot's internal SQLite database.

## 2. Hardware Test Mode (Admin Only)

The UI provides direct hardware overrides for diagnostic purposes. **These bypass standard safety checks and must be used with caution.**

- **Indicators:** Force the robot's light bars or buzzers to specific states (e.g., *Blink Green*, *Solid Red*) to verify wiring and CAN bus communication.
- **Motors (Safe Pulse):** Issues a momentary "nudge" command to the drive motors to verify encoder feedback and motor controller health without causing dangerous runaway movement.

## 3. Network Configuration

You can manage the robot's wireless connection directly from the interface, removing the need to SSH into the operating system.

- **Wi-Fi Scanning:** View available networks and their signal strengths.
- **Connection Management:** Connect to new SSIDs by providing the password.
- **Interface Configuration:** Switch the robot's network adapter between **DHCP** (automatic IP) and **Static IP** assignments.
- **Wireless Toggle:** Enable or disable the wireless radio entirely.

## 4. UI Preferences & Appearance

Operators can heavily customize the interface to suit their operational environment.

### Basic Settings
- **Refresh Rates:** Adjust how often the UI polls the robot for telemetry (useful for slow network connections).
- **Screen Gestures:** Enable touch-friendly gestures for zooming and panning on tablet devices.

### Appearance
- **Themes:** Switch between **Industrial Dark**, **Light Mode**, or follow the OS system theme.
- **Languages:** Select the display language. The UI uses an integrated translation engine to instantly swap localization strings.

### Lidar Visualization
You can customize how the raw laser scan is drawn on the 2D map:
- Toggle between Points or connecting Lines.
- Apply a **Distance Gradient** (colors change based on proximity to the robot) or enforce a **Single Color** for higher contrast against the map.

## 5. Battery Telemetry

The Settings tab includes a dedicated **Battery Dashboard**.

This panel provides real-time readouts straight from the BMS (Battery Management System), including:
- A **Usage History** chart that graphs battery consumption over the last 5 minutes.
- Voltage and Current draw.
- Remaining Capacity and Design Capacity.
- Cell Temperatures.
- Total Charge Cycles (useful for scheduling maintenance).

## 7. ROS 2 Parameters (Advanced)

For advanced tuning and configuration, operators with sufficient permissions can access the Parameter settings:

### Nav2 Parameters
This section allows for high-level motion tuning without editing configuration files directly.
- Adjust Cruise Speed, Turn Speed, and Acceleration.
- Modify the robot's physical footprint and padding for collision avoidance.
<br>
<img src="images/home-tab/parameters-nav2.png" alt="Nav2 Parameters" style="max-width: 500px; width: 100%; border: 1px solid #333; border-radius: 4px;">
<br>

### Topic Configuration
This tab displays the active ROS 2 topics mapped to various UI functions.
- View bindings for battery, velocity commands, map data, and diagnostics.
- Useful for verifying the UI is subscribed to the correct data streams after a deployment change.
<br>
<img src="images/home-tab/parameters-topic-config.png" alt="Topic Configuration" style="max-width: 500px; width: 100%; border: 1px solid #333; border-radius: 4px;">
<br>

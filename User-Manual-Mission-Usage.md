# User Manual: Mission & Navigation Usage

<p align="center">
  <b>How to control the robot, start workflows, and monitor active missions.</b>
</p>

<p align="center">
  <a href="User-Manual">
    <img src="https://img.shields.io/badge/Back%20to-User%20Manual-blue?style=for-the-badge">
  </a>
</p>

---

## 1. Manual Control Modes

Before starting an autonomous mission, you must ensure the robot is in the correct operating mode.

### Operating Modes
- **Manual Mode:** The robot is controlled exclusively via the physical joystick, gamepad, or the on-screen UI joystick. Autonomy is disabled. When you open the UI joystick, you can also set the speed limit here.
<br>
<img src="images/home-tab/other-images/Opens a joystick you can set the speed here.png" alt="Joystick Speed Setting" style="max-width: 500px; width: 100%; border: 1px solid #333; border-radius: 4px;">
<br>
- **Auto Mode (Stack Mode):** The robot hands control over to the ROS 2 navigation stack. It is now ready to accept autonomous missions.

**Important:** If the robot encounters a critical error or E-Stop, it will automatically drop out of Auto Mode. You must manually intervene, clear the error, and switch back to Auto Mode.

### Relocation (Localization)
If the robot is turned on or loses its position, it needs to be localized on the map.
- **Auto Reloc:** The system attempts to automatically match its current laser scan against the known map.
- **Manual Reloc:** You manually drag a pose arrow on the 2D map to tell the robot exactly where it is.
- **MAR (Manual + Auto Reloc):** This feature first lets you do a manual relocation to give the robot a rough starting guess, and then it automatically triggers an auto reloc to snap to the precise position.
<br>
<img src="images/home-tab/other-images/Relocation Here we have Auto Reloc Manula Reloc and MAR which first lets u do manual reloc then automatically triggers auto reloc.png" alt="Relocation Options" style="max-width: 500px; width: 100%; border: 1px solid #333; border-radius: 4px;">
<br>

## 2. Starting Autonomous Navigation

There are three primary ways to send the robot to a destination via the **Home** tab sidebar:

### Free Navigation
1. Select **Free Nav**.
2. Click any location on the map.
3. The robot will use the `Nav2` stack to independently calculate the shortest, safest route around obstacles to reach the goal.
<br>
<img src="images/home-tab/free-nav.png" alt="Free Navigation" style="max-width: 500px; width: 100%; border: 1px solid #333; border-radius: 4px;">
<br>

### Path Mode (Ad-Hoc)
1. Select **Path Mode**.
2. Draw a temporary path on the map using waypoints.
3. Click **Start**. The robot will strictly follow the drawn segments, ignoring shorter free-space routes.
<br>
<img src="images/home-tab/other-images/Path modeSaved Path mode.png" alt="Path Mode" style="max-width: 500px; width: 100%; border: 1px solid #333; border-radius: 4px;">
<br>

### Saved Path Mode
1. Select **Saved Path Mode**.
2. Choose a path from your database (created previously in the Map Editor).
3. The robot will execute the path. If the path is configured to "Loop", the robot will repeat the route indefinitely until cancelled.

## 3. Mission Management & Fallbacks

Once a mission starts, the bottom status bar and the right-side notification panel will update with the mission's progress.

### Cancelling and Pausing
- You can issue a **Cancel Nav** command at any time to immediately halt the robot and discard the current mission.
- **Pause/Resume** (if supported by your specific hardware profile) temporarily halts the robot without discarding the goal.

### Nearest-Path Fallback
During complex missions (especially those involving docking), the robot may fail a specific step (e.g., a shelf has been moved and is missing).

If the **Nearest-Path Fallback** is enabled, the robot will not completely fail the mission. Instead, it will abort the specific docking action, automatically search the database for the nearest saved path, and transition onto that path to continue its workflow or return to a safe holding area.

## 4. Hardware Controls (Lift)

If your robot is equipped with a lifting mechanism (for pallets or shelves), you can control it manually from the UI when not in an active mission.

- Use the **UP** and **DOWN** buttons to actuate the lift.
- The UI displays a **Status Word** indicating if the lift is currently "Top", "Bottom", or "Moving".
<br>
<img src="images/home-tab/other-images/Lift Control.png" alt="Lift Control" style="max-width: 500px; width: 100%; border: 1px solid #333; border-radius: 4px;">
<br>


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

<h2 align="center">Welcome to OpenRosWarehouse</h2>

<p align="center">
  OpenRosWarehouse is the documentation hub for a warehouse robot software platform built around ROS 2, autonomous mobile robot workflows and real robot operation.
</p>

<p align="center">
  The platform connects the operator interface, warehouse map data, robot missions, navigation logic, shelf workflows, safety behavior and developer tools into one software system.
</p>

<h2>System Flow</h2>

```text
Operator or Developer
        ↓
Web UI or Desktop App
        ↓
Core ROS 2 System
        ↓
Maps, Missions, Zones, Navigation and Safety
        ↓
Shelf Logic, Tools and Robot Workflows
        ↓
Warehouse UGV
```
<br>
<h2>Platform Areas</h2>

<table>
  <tr>
    <td align="center" width="33%">
      <h3>Maps</h3>
      <p>Warehouse maps, layers, editing tools and navigation references.</p>
    </td>
    <td align="center" width="33%">
      <h3>Zones and Paths</h3>
      <p>Warehouse movement logic, path behavior, action points and navigation structure.</p>
    </td>
    <td align="center" width="33%">
      <h3>Missions</h3>
      <p>Repeatable robot workflows built from navigation and action logic.</p>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>Navigation</h3>
      <p>Navigation request handling, arbitration and robot motion flow.</p>
    </td>
    <td align="center">
      <h3>Shelf System</h3>
      <p>Shelf detection, pose refinement, alignment and insertion workflows.</p>
    </td>
    <td align="center">
      <h3>Safety</h3>
      <p>Motion restrictions, safety state handling and command control logic.</p>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>Web UI</h3>
      <p>Browser based interface for controlling and configuring the robot.</p>
    </td>
    <td align="center">
      <h3>Desktop App</h3>
      <p>Desktop shell for launching and connecting to the robot UI.</p>
    </td>
    <td align="center">
      <h3>Tools</h3>
      <p>Utilities for scans, transforms, relocalization, testing and debugging.</p>
    </td>
  </tr>
</table>

<br>

<h2>Recent Updates Since The Last Wiki Sync</h2>

<ul>
  <li><b>Desktop connection manager:</b> the desktop app now stores multiple robot entries, probes robot health and network state, and launches the correct workspace directly.</li>
  <li><b>Advanced network configuration:</b> robot-side APIs and the desktop app now support wireless scan and connect, interface DHCP or static IPv4 configuration, and wireless enable or disable actions.</li>
  <li><b>Role-based access flow:</b> <code>/user</code> stays open for viewer operation, while <code>/editor</code>, <code>/device-config</code>, and <code>/dev</code> now follow a database-backed role model.</li>
  <li><b>Admin operations:</b> admin users can manage users and download the live SQLite database from the main web workspace.</li>
</ul>

<br>

<h2>About NEXT Robotics Lab</h2>

<p>
  OpenRosWarehouse was developed at <b>NEXT Robotics Lab Co., Ltd.</b>, a robotics company in Thailand working with autonomous mobile robot systems and automation solutions for industrial environments.
</p>

<p>
  The software was created around practical warehouse robot needs, including robot operation, map based workflows, mission execution, navigation behavior, shelf interaction and developer level debugging.
</p>

<br>

<h2>How to Use This Wiki</h2>

<details>
<summary><b>For users and operators</b></summary>

Start with the <b>User Manual</b>.

This section will explain the software from the user side. It will cover the interface, robot connection flow, map usage, mission usage, shelf execution and normal troubleshooting.

</details>

<details>
<summary><b>For developers</b></summary>

Start with the <b>Developers Guide</b>.

This section will explain the internal architecture, ROS 2 packages, node responsibilities, launch structure, interfaces, debugging tools and extension points.

</details>



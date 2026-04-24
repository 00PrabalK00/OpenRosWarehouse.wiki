# OpenRosWarehouse Wiki

<p align="center">
  <img src="https://lh3.googleusercontent.com/p/AF1QipOXVCpP2ZmDP12C4koGDvYlBJEqTRObA4TiXWUJ=w980-h200-n-k-no-nu" width="100%" alt="NEXT Robotics Lab">
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=170&text=OpenRosWarehouse&fontAlign=50&fontAlignY=38&desc=ROS%202%20Warehouse%20UGV%20Software%20Platform&descAlign=50&descAlignY=60" width="100%" alt="OpenRosWarehouse header">
</p>

<p align="center">
  <b>Developed at NEXT Robotics Lab Co., Ltd.</b>
</p>

<p align="center">
  <b>ROS 2 based warehouse UGV software for robot operation, maps, missions, shelf workflows, safety logic and developer tools.</b>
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

<br>

<h2>Documentation Paths</h2>

<table>
  <tr>
    <td align="center" width="50%">
      <h2>User Manual</h2>
      <p>
        For operators, testers and users who need to understand how to use the robot software without reading the source code.
      </p>
      <p>
        <a href="User-Manual"><b>Open User Manual</b></a>
      </p>
    </td>
    <td align="center" width="50%">
      <h2>Developers Guide</h2>
      <p>
        For developers working on ROS 2 nodes, system architecture, integrations, launch files, debugging and future extensions.
      </p>
      <p>
        <a href="Developers-Guide"><b>Open Developers Guide</b></a>
      </p>
    </td>
  </tr>
</table>

<br>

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

OpenRosWarehouse acts as the software bridge between the person using the robot and the physical warehouse UGV.

The UI gives access to the robot system.  
The backend sends requests into ROS 2.  
The core nodes decide how each request should be handled.  
The navigation, map, mission, safety and shelf systems execute the robot workflow.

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

<details>
<summary><b>Documentation status</b></summary>

This wiki will be built page by page.

Only the landing page is being created first.  
The User Manual and Developers Guide will be created as main entry pages next.  
Individual module pages should be added later only when each part of the software is ready to document properly.

</details>

<br>

<h2>Quick Links</h2>

<p align="center">
  <a href="User-Manual">
    <img src="https://img.shields.io/badge/User%20Manual-Start%20Here-blue?style=for-the-badge">
  </a>
  <a href="Developers-Guide">
    <img src="https://img.shields.io/badge/Developers%20Guide-Start%20Here-green?style=for-the-badge">
  </a>
</p>

<br>

<h2>OpenRosWarehouse at a Glance</h2>

```text
UI
↓
Backend
↓
ROS 2 Core Nodes
↓
Navigation, Missions, Maps and Safety
↓
Shelf Workflows and Tools
↓
Robot
```

<p align="center">
  <b>This page is the entry point. The rest of the wiki should grow gradually as the software becomes stable.</b>
</p>
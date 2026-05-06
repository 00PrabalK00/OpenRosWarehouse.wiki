# User Manual

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=170&text=User%20Manual&fontAlign=50&fontAlignY=38&desc=OpenRosWarehouse%20Operator%20Documentation&descAlign=50&descAlignY=60" width="100%" alt="OpenRosWarehouse User Manual header">
</p>

<p align="center">
  <b>Operator focused documentation for using the OpenRosWarehouse warehouse UGV software platform.</b>
</p>

<p align="center">
  <a href="Home">
    <img src="https://img.shields.io/badge/Back%20to-Wiki%20Home-blue?style=for-the-badge">
  </a>
  <a href="Developers-Guide">
    <img src="https://img.shields.io/badge/Open-Developers%20Guide-green?style=for-the-badge">
  </a>
</p>

<br>

<h2 align="center">User Documentation Hub</h2>

<p align="center">
  This page is the starting point for people using OpenRosWarehouse from the software interface.
</p>

<p align="center">
  The User Manual explains how to use the platform without needing to understand the internal ROS 2 source code.
</p>

<br>

---

## Purpose of this manual

The User Manual is for operators, testers and users who interact with the robot through the OpenRosWarehouse interface.

This manual focuses on how to use the system from the outside.

<table>
  <tr>
    <td><b>Robot operation</b></td>
    <td>How to connect to the robot, understand the interface and send robot actions</td>
  </tr>
  <tr>
    <td><b>Map usage</b></td>
    <td>How to work with warehouse maps, points, zones and paths from the UI</td>
  </tr>
  <tr>
    <td><b>Mission usage</b></td>
    <td>How to start, monitor and understand robot workflows</td>
  </tr>
  <tr>
    <td><b>Shelf workflows</b></td>
    <td>How shelf related actions are triggered, monitored and understood from the user side</td>
  </tr>
  <tr>
    <td><b>Settings and parameters</b></td>
    <td>How to view and update robot settings safely through the interface</td>
  </tr>
  <tr>
    <td><b>Basic troubleshooting</b></td>
    <td>How to understand common user level problems before calling a developer</td>
  </tr>
</table>

<br>

---

## Who should use this manual

<table>
  <tr>
    <td align="center" width="33%">
      <h3>Operators</h3>
      <p>People controlling the robot during normal warehouse operation.</p>
    </td>
    <td align="center" width="33%">
      <h3>Testers</h3>
      <p>People checking robot workflows, UI behavior, map logic and shelf actions.</p>
    </td>
    <td align="center" width="33%">
      <h3>Setup Users</h3>
      <p>People preparing maps, points, paths, parameters and mission data before operation.</p>
    </td>
  </tr>
</table>

<br>

---

## What this manual does not cover

This manual is not meant to explain the internal codebase.

For ROS 2 packages, node architecture, launch files, backend logic, controller behavior and debugging internals, use the <a href="Developers-Guide"><b>Developers Guide</b></a>.

<table>
  <tr>
    <td><b>User Manual</b></td>
    <td>Explains how to use the software</td>
  </tr>
  <tr>
    <td><b>Developers Guide</b></td>
    <td>Explains how the software works internally</td>
  </tr>
</table>

<br>

---

## Entry points

<table>
  <tr>
    <td align="center" width="33%">
      <h3>Interface Overview</h3>
      <p>Start here to understand the main screens, buttons and software layout.</p>
      <p><b><a href="Home-Tab">Open Home Tab Guide</a></b></p>
    </td>
    <td align="center" width="33%">
      <h3>Robot Connection</h3>
      <p>Learn the current desktop manager flow, advanced network setup, and how to reconnect over the robot wireless IP.</p>
      <p><b><a href="Robot-Connection">Open Robot Connection Guide</a></b></p>
    </td>
    <td align="center" width="33%">
      <h3>Map Usage</h3>
      <p>Learn how maps, points, zones and paths are used from the operator side.</p>
      <p><b><a href="User-Manual-Map-Usage">Open Map Usage Guide</a></b></p>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>Mission Usage</h3>
      <p>Learn how robot workflows are started, monitored and understood.</p>
      <p><b><a href="User-Manual-Mission-Usage">Open Mission Usage Guide</a></b></p>
    </td>
    <td align="center">
      <h3>Docking & Recognition</h3>
      <p>Learn how shelf templates are created and docking actions are executed.</p>
      <p><b><a href="User-Manual-Docking-Actions">Open Docking Guide</a></b></p>
    </td>
    <td align="center">
      <h3>Settings & System</h3>
      <p>Learn how robot settings, networks, and hardware tests are managed.</p>
      <p><b><a href="User-Manual-Settings">Open Settings Guide</a></b></p>
    </td>
  </tr>
</table>

<br>

---

## Current user-facing changes

The platform changed in a few important ways after the previous wiki sync:

- The desktop app is now a real connection manager instead of a thin launcher.
- Wireless configuration can now be performed from the advanced configuration view.
- Viewer access is intentionally open on `/user`.
- Editor and admin workspaces now use login-based access control.
- Admin users can manage users and download the database from the browser workspace.

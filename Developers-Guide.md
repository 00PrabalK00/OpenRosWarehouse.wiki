# Developers Guide

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=170&text=Developers%20Guide&fontAlign=50&fontAlignY=38&desc=OpenRosWarehouse%20Technical%20Documentation&descAlign=50&descAlignY=60" width="100%" alt="OpenRosWarehouse Developers Guide header">
</p>

<p align="center">
  <b>Technical documentation for the OpenRosWarehouse ROS 2 warehouse UGV software platform.</b>
</p>

<p align="center">
  <a href="Home">
    <img src="https://img.shields.io/badge/Back%20to-Wiki%20Home-blue?style=for-the-badge">
  </a>
  <a href="User-Manual">
    <img src="https://img.shields.io/badge/Open-User%20Manual-green?style=for-the-badge">
  </a>
</p>

<br>

<h2 align="center">Developer Documentation Hub</h2>

<p align="center">
  This page is the starting point for developers working on OpenRosWarehouse.
</p>

<p align="center">
  It explains how the software is organized, how the ROS 2 packages connect, how the robot logic flows through the system and where future technical pages will be added.
</p>

<br>

---

## Purpose of this guide

The Developers Guide is for anyone who needs to understand the internal structure of OpenRosWarehouse.

This includes ROS 2 developers, UI developers, robot integration engineers and anyone extending the warehouse robot software stack.

This guide focuses on:

<table>
  <tr>
    <td><b>Architecture</b></td>
    <td>How the main software layers connect together</td>
  </tr>
  <tr>
    <td><b>ROS 2 packages</b></td>
    <td>What each package is responsible for</td>
  </tr>
  <tr>
    <td><b>Node flow</b></td>
    <td>How robot commands move through the system</td>
  </tr>
  <tr>
    <td><b>Interfaces</b></td>
    <td>How messages, services and actions are shared between modules</td>
  </tr>
  <tr>
    <td><b>Debugging</b></td>
    <td>How to inspect robot state, scans, transforms, maps and runtime behavior</td>
  </tr>
  <tr>
    <td><b>Extension</b></td>
    <td>How new modules should be added without breaking the existing platform</td>
  </tr>
</table>

<br>

---

## Developer entry points

<table>
  <tr>
    <td align="center" width="33%">
      <h3>System Architecture</h3>
      <p>Understand the full software stack from UI to robot execution.</p>
      <p><b>Coming soon</b></p>
    </td>
    <td align="center" width="33%">
      <h3>Repository Structure</h3>
      <p>Understand what each folder and ROS 2 package is responsible for.</p>
      <p><b>Coming soon</b></p>
    </td>
    <td align="center" width="33%">
      <h3>Core Nodes</h3>
      <p>Understand the main ROS 2 nodes and their responsibilities.</p>
      <p><b>Coming soon</b></p>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>Navigation Flow</h3>
      <p>Understand how navigation requests are received, routed and executed.</p>
      <p><b>Coming soon</b></p>
    </td>
    <td align="center">
      <h3>Map Architecture</h3>
      <p>Understand map data, layers, zones, action points and metadata flow.</p>
      <p><b>Coming soon</b></p>
    </td>
    <td align="center">
      <h3>Docking System</h3>
      <p>Understand shelf detection, pose refinement, insertion and validation logic.</p>
      <p><b>Coming soon</b></p>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>Safety Layer</h3>
      <p>Understand safety gating, command control and motion restriction logic.</p>
      <p><b>Coming soon</b></p>
    </td>
    <td align="center">
      <h3>Web UI Backend</h3>
      <p>Understand how the Flask UI backend connects to the ROS 2 system.</p>
      <p><b>Coming soon</b></p>
    </td>
    <td align="center">
      <h3>Debugging Tools</h3>
      <p>Understand scan tools, transform tools, relocalization helpers and testing utilities.</p>
      <p><b>Coming soon</b></p>
    </td>
  </tr>
</table>

<br>


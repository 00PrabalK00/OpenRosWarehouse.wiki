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

---

## 1. Interface & Design System

The OpenRosWarehouse interface uses a modern, industrial design system optimized for high-visibility warehouse environments.

- **Theme Selection:** Operators can choose between **Dark** (Industrial Default), **Light**, or **Follow System** via the Settings tab.
- **Global Design Rules:** All buttons, inputs, and controls follow a unified color-coded system:
    - <span style="color:#60a5fa">**Blue:**</span> Primary actions (Save, Start, Load).
    - <span style="color:#f87171">**Red:**</span> Destructive actions (Delete, Stop, E-Stop).
    - <span style="color:#a78bfa">**Purple:**</span> Contextual or metadata actions.
- **Language Support:** The UI supports on-the-fly language switching (English, Chinese, Thai) with robust Google Translate integration.

## 2. Properties Panel (Inspector)

When you click on a map object (Path, Zone, or Filter Rule), the **Properties Panel** slides out from the right. It provides deep insights and management tools:

- **Path Details:** View path length, segment counts, and endpoints. You can also override path direction (Uni/Bi/Reverse) directly from the inspector.
- **Zone Details:** View precise coordinates, classification (Action, Charge, Normal), and heading.
- **Segment Overrides:** For selected path segments, you can apply specific motion or safety constraints.
- **Filter Rules:** Manage No-Go, Restricted, and Slow zones with visual tags and quick-delete actions.

## 3. Recognition Mode

**RECOGNITION** mode allows users to define physical assets that the robot can identify using its sensors (LiDAR/Camera).

- **Library Management:** Create, save, and duplicate templates for Shelves, Pallets, and Chargers.
- **Critical Dimensions:**
    - **Shelf Height:** Define the physical height of the shelf from the floor. 
    - **Physical Modeling:** The UI automatically calculates the **Estimated Lift Time** based on the shelf height and current motor RPM, helping operators plan mission durations.
- **Geometry Editor:** Draw capture zones and anchor points to define how the robot "sees" the asset.

## 4. Docking & Workflow Integration

The system automates complex docking maneuvers through **Action Points**.

- **Linking Templates:** When creating a "Shelf" action point, you link it to a template from your library. The UI provides a summary of the dimensions and lift time for verification.
- **Docking Pre-points:** Configure a "Pre-point" waypoint that the robot must reach before starting a precision scan. This ensures the robot is correctly oriented for a successful dock.
- **Safety Fallbacks:**
    - **Nearest-Path Fallback:** If a shelf is missing or cannot be detected, the robot will automatically transition to the nearest safe path to continue its mission instead of stalling.
    - **Dynamic Safety Gating:** During the final insertion into a shelf, the robot automatically adjusts its safety distances to allow for the close proximity required for successful docking.

## 5. Settings & System Management

Access system-level controls via the **Settings** tab:

- **Hardware Test Mode:** (Admin only) Safely pulse indicators (Blink Green, Solid Red) or nudge motors to verify physical health.
- **User Management:** Create and delete user accounts and manage access roles (Viewer, Editor, Admin).
- **Network Config:** Scan for Wi-Fi networks and configure static or DHCP IP addresses directly from the connection manager.
- **Database Backups:** Download the live robot database (SQLite) for backup or troubleshooting.

<br>

---

## Current user-facing changes

The platform changed in a few important ways after the previous wiki sync:

- **Lift Modeling:** Added physical height parameters and automatic travel time estimation.
- **Redesigned Inspector:** Unified the properties view with better icons, tags, and hierarchy.
- **Theme Support:** Full support for professional Light Mode across all components.
- **Desktop Connection Manager:** The desktop app now stores multiple robot entries and probes health.
- **Role-based access:** Editor and Admin features are now protected by secure login.

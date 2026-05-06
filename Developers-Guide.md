# Developers Guide

This page is the entry point for the developer documentation for `OpenRosWarehouse`.

The manual is split across linked pages so future maintainers can move through the system by concern instead of scrolling one oversized page.

## Reading Map

1. [Developer Manual: Repository Overview](Developer-Manual-Repository-Overview)
2. [Developer Manual: Runtime And Launch](Developer-Manual-Runtime-And-Launch)
3. [Developer Manual: ROS 2 Nodes And Interfaces](Developer-Manual-ROS2-Nodes-And-Interfaces)
4. [Developer Manual: Subsystems And Algorithms](Developer-Manual-Subsystems-And-Algorithms)
5. [Developer Manual: Build, Test, And Workflow](Developer-Manual-Build-Test-And-Workflow)
6. [Developer Manual: Debugging And Safe Modification](Developer-Manual-Debugging-And-Safe-Modification)
7. [Developer Manual: Integration, Risks, And Roadmap](Developer-Manual-Integration-Risks-And-Roadmap)

## Suggested Paths

For a new developer:

1. [Repository Overview](Developer-Manual-Repository-Overview)
2. [Runtime And Launch](Developer-Manual-Runtime-And-Launch)
3. [ROS 2 Nodes And Interfaces](Developer-Manual-ROS2-Nodes-And-Interfaces)

For navigation, missions, docking, or safety work:

1. [Runtime And Launch](Developer-Manual-Runtime-And-Launch)
2. [ROS 2 Nodes And Interfaces](Developer-Manual-ROS2-Nodes-And-Interfaces)
3. [Subsystems And Algorithms](Developer-Manual-Subsystems-And-Algorithms)
4. [Debugging And Safe Modification](Developer-Manual-Debugging-And-Safe-Modification)

For UI or backend work:

1. [Repository Overview](Developer-Manual-Repository-Overview)
2. [ROS 2 Nodes And Interfaces](Developer-Manual-ROS2-Nodes-And-Interfaces)
3. [Subsystems And Algorithms](Developer-Manual-Subsystems-And-Algorithms)
4. [Build, Test, And Workflow](Developer-Manual-Build-Test-And-Workflow)

For architecture cleanup or project planning:

1. [Integration, Risks, And Roadmap](Developer-Manual-Integration-Risks-And-Roadmap)
2. Cross-reference the owning packages in [Repository Overview](Developer-Manual-Repository-Overview)

## Coverage

The linked pages document:

- Package structure and ownership
- Launch flow and stack management
- Nodes, topics, services, actions, and TF assumptions
- Missions, maps, zones, safety, relocalization, docking, and shelf logic
- Flask UI backend and ROS bridge integration
- Hardware and sensor integration points
- Build, run, testing, rosbag, and debugging workflows
- Safe modification guidance
- Technical debt, risks, and a practical roadmap

## Recent Engineering Updates

The largest changes after the previous wiki sync were:

- The Electron desktop app was upgraded from a simple launcher into a robot connection manager with grouped robot entries, live probing, direct page launch, and advanced network configuration.
- `zone_web_ui` gained role-aware routing for viewer, editor, and admin workspaces plus JSON APIs for session state, user management, database download, and robot network configuration.
- `ros_bridge.py` now exposes robot-side helpers for Wi‑Fi scan and connect, network status, DHCP or static IPv4 writes, and wireless enable or disable actions.
- The `/user` route remains the operator-facing shell, while `/editor`, `/device-config`, and `/dev` now enforce role-based access.

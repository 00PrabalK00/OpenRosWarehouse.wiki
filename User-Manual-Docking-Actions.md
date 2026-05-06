# User Manual: Docking & Recognition

<p align="center">
  <b>How to configure shelf templates, test vision recognition, and execute docking maneuvers.</b>
</p>

<p align="center">
  <a href="User-Manual">
    <img src="https://img.shields.io/badge/Back%20to-User%20Manual-blue?style=for-the-badge">
  </a>
</p>

---

## 1. Introduction to Recognition Mode

The **Recognition** tab is a dedicated workspace for defining physical objects that the robot needs to interact with. Instead of relying purely on fixed coordinates, the robot uses its sensors (LiDAR and Cameras) to identify the exact position and orientation of these objects in real-time.

This is critical for **Docking** (driving underneath a shelf or picking up a pallet), as the physical object might not be perfectly aligned with the map.

## 2. Managing the Asset Library

### Creating a Template
1. Open the **Recognition** tab.
2. Select an asset category (e.g., Shelves, Pallets).
3. Click **New Template**.
4. The **Inspector Panel** will open, allowing you to define the asset.

### Critical Dimensions
You must accurately measure the physical object and enter the dimensions:
- **Width & Depth:** The outer bounding box of the legs/supports.
- **Opening Width:** The distance between the inner faces of the legs (must be wide enough for the robot to pass through).
- **Shelf Height:** The physical height of the shelf from the floor.

### Lift Time Modeling
When you enter the **Shelf Height**, the UI will automatically calculate an **Estimated Lift Time**. 

This calculation uses a kinematic model (based on the motor's RPM and the distance from the robot's retracted state to the shelf) to tell you exactly how many seconds the lift actuator will run during a docking sequence.

### Geometry Editor
In the center canvas, you define the "Shape" the sensor should look for:
- **Capture Zones (Rectangles):** The general area the robot should search.
- **Anchor Points & Endpoints:** Specific features (like the center of a shelf leg) the algorithm must identify to confirm a match.

## 3. Linking Templates to the Map

To use a template, you must link it to a physical location on the map using an **Action Zone**.

1. Go to the **Map Editor** and place an **Action Zone**.
2. In the Properties Panel, set the **Point Type** to `Shelf`.
3. A new section will appear allowing you to select your saved template from the library.
<br>
<img src="images/home-tab/poi-action-point-docking-settings.png" alt="Docking Settings" style="max-width: 500px; width: 100%; border: 1px solid #333; border-radius: 4px;">
<br>
4. **Auto Recognition:** Toggle this to `ON` so the robot automatically turns on its sensors when it approaches the zone.

### Pre-Points
For tight maneuvers, you can configure a **Pre-Point**. 
This forces the robot to navigate to a safe staging area (e.g., 2 meters in front of the shelf) and align itself perfectly before initiating the final, blind insertion maneuver.

## 4. The Docking Sequence

When you send the robot to an Action Zone linked to a Shelf, the following automated sequence occurs:

1. **Navigation:** The robot drives to the **Pre-Point** using standard collision-avoidance navigation.
2. **Recognition:** The robot halts, enables the `shelf_detector` node, and scans the area using the parameters defined in your template.
3. **Safety Gating:** The robot temporarily disables strict distance-based obstacle holds. This **Dynamic Safety Gating** allows the robot to drive extremely close to the shelf legs without triggering an emergency stop.
4. **Insertion:** The robot drives under the shelf.
5. **Actuation:** The robot triggers the `lift_up` command, running the motor for the exact duration calculated by the **Lift Time Model**.
<br>
<img src="images/home-tab/manual-shelf-docking.png" alt="Shelf Docking" style="max-width: 500px; width: 100%; border: 1px solid #333; border-radius: 4px;">
<br>
6. **Completion:** The robot restores standard safety settings and is ready for the next command.

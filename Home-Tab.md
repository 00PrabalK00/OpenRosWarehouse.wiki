# Home Tab

Part of the [User Manual](User-Manual).

## Purpose

The Home tab is the main operating screen of OpenRosWarehouse. This is where the user sees the map, robot status, saved POIs, saved paths, path tools, manual controls, relocation tools, lift controls, shelf controls, and edit tools.

The screenshots used to write this page came from the `Image/Home Tab` folder in the repository, so the workflow below matches the provided UI set.

![Main Home Page](images/home-tab/main-home-page.png)

## What You See On The Home Tab

From the `Main Home Page` screenshot, the screen is organized into five main areas:

- top action bar
- left mode bar
- center live map area
- right overview panel
- bottom robot status strip

### Top Action Bar

The top action bar contains the main action buttons that are used during operation:

- `EDIT`
- `RELOC`
- `MOVE`
- `LIFT`
- `SHELF`
- `START NAV`
- `CANCEL NAV`
- `PAUSE NAV`
- `PARAM`

Use this row for high-level robot interaction. In normal operation, most user actions start from one of these buttons.

### Left Mode Bar

The left side bar changes how the map click behavior works. From the screenshots, the main modes are:

- `FREE NAV`
- `PATH MODE`

When edit mode is enabled, the left bar changes into editing tools such as:

- `NEW ZONE`
- `ZONE HDG`
- `DRAW`
- `BEZIER`
- `RET HDG`
- `CLEAR`

### Center Map Area

The center panel is the working map. This is where the user:

- clicks POIs and action points
- draws or edits paths
- selects free-navigation targets
- edits map rules
- views saved names like `A1`, `A2`, `PRE-POINT`, `SHELF11`, and saved paths such as `FullRun`

### Right Overview Panel

From the `Quick Overview Of Robot` and `Robot Properties` screenshots, the right panel shows live robot information such as:

- robot ID
- control mode
- base frame
- localization percentage
- speed
- saved zones count
- pose `(x, y, theta)`
- active map
- map geometry
- robot status

This panel also has an `OBJECTS` tab where the operator can see saved zones and saved paths.

### Bottom Status Strip

From the `Quick Overview Of Robot` screenshot, the bottom strip gives a compact live summary of:

- connection state
- battery percentage
- mode
- localization status
- speed
- robot state
- stack state

This is the fastest place to confirm whether the robot is connected and ready.

![Quick Overview Of Robot](images/home-tab/quick-overview-of-robot.png)

## Normal Home Tab Workflow

For normal day-to-day usage, the usual order is:

1. Open the Home tab.
2. Check the bottom status strip for connection, battery, mode, localization, and stack state.
3. Check the right overview panel for robot status and active map.
4. Choose the operation you want:
   - free navigation
   - path mode
   - relocate
   - manual drive
   - lift control
   - shelf workflow
   - edit mode
   - parameters

## Main Operation Buttons

## Free Nav

From the `Free Nav` screenshot, this mode opens a list called `Navigate to Zone / POI`.

![Free Nav](images/home-tab/free-nav.png)

Typical behavior:

1. Click `FREE NAV`.
2. A list of saved destinations appears.
3. Choose a destination such as `A1`, `A2`, `PRE-POINT`, or `SHELF11`.
4. The robot navigates to that saved point.

Use Free Nav when you want a direct move to a saved point without using a saved path network.

Best use cases:

- go to a single known station
- send the robot to a shelf pre-point
- move the robot to a saved inspection or waiting point

## Path Following And Path Mode

From the screenshot named `Path Following, Follow Path = Follow Pre Defined Path , Path Mode = Tell Robot to enter path from nearest POI then click any POI in that path the robot will use A star to navigate to that POI`, there are two different path concepts:

![Path Following And Path Mode](images/home-tab/path-following-and-path-mode.png)

- `Follow Path`
- `Path Mode`

### Follow Path

Use Follow Path when you want the robot to execute a full saved path as a predefined route.

Examples from the screenshot:

- `Follow saved path: FullRun`
- `Follow saved path: Main`
- `Follow saved path: back`

### Path Mode

Use Path Mode when you want the robot to join a saved path from the nearest useful point and then continue toward a selected POI on that path.

This is useful when:

- the robot is not currently at the start of the path
- you want to send the robot to one point within a path instead of running the whole path
- you want the software to choose an entry point into the saved route

The screenshot description says the robot will use A-star to reach the selected POI in the path.

## Relocate

From the `Relocate` screenshot, the relocation menu includes:

![Relocate](images/home-tab/relocate.png)

- `Manual`
- `Auto`
- `MAR`
- `PGV`

Use relocation when the robot pose is missing, wrong, or unstable.

### Manual Relocate

Use this when the operator wants to manually set or assist the robot pose.

### Auto Relocate

Use this when the system should attempt automatic localization recovery using LiDAR scan matching (`auto_reloc` service).

### PGV Relocate (Matrix Tag)

Use this when the PGV localization stack is enabled. If the robot is positioned directly over a known Matrix Tag on the floor, the system will automatically read the tag, calculate the absolute pose from the tag map, and jump the robot's localization (`/initialpose`) to the exact real-world coordinates. This completely corrects any accumulated odometry drift.

### MAR

This is shown in the menu but the screenshot alone does not fully define it.

Unclear or needs verification:

- what `MAR` stands for in operator terminology
- when the operator should prefer it over manual or auto relocate

## Manual Move

From the `Manual Joy Stick` screenshot, the `MOVE` button opens `Manual Control`.

![Manual Joy Stick](images/home-tab/manual-joystick.png)

The panel includes:

- a virtual joystick
- a speed slider
- keyboard hint `W/A/S/D`

Typical use:

1. Click `MOVE`.
2. Adjust the speed limit if needed.
3. Drag the joystick to steer.
4. Use keyboard control if supported in the current browser setup.

Use manual move only when it is safe to do so and the path around the robot is clear.

## Lift Control

From the `Lift Control` screenshot, the lift panel includes:

![Lift Control](images/home-tab/lift-control.png)

- up button
- down button
- raw status
- top limit
- bottom limit
- direction

Typical use:

1. Click `LIFT`.
2. Press up or down.
3. Watch the limit indicators.
4. Confirm the lift stops correctly.

Important operator note:

- if a top or bottom limit looks wrong, stop and verify hardware before continuing repeated commands

## Shelf Controls

From the `Manual Shelf Docking` screenshot, the shelf panel includes:

![Manual Shelf Docking](images/home-tab/manual-shelf-docking.png)

- `TURN ON`
- `COMMIT`
- detector state
- hotspots count
- solve state
- intensity
- center
- live shelf geometry panel

Typical use:

1. Click `SHELF`.
2. Use `TURN ON` to start the shelf detector.
3. Wait until the live shelf geometry starts showing data.
4. Confirm the shelf target looks correct.
5. Use `COMMIT` when the detected shelf target is acceptable for the next step in the workflow.

This panel is for shelf-related alignment and docking preparation. Do not commit if the detector is unstable or the geometry area is empty.

## Start, Pause, And Cancel Navigation

The top action bar also includes:

- `START NAV`
- `PAUSE NAV`
- `CANCEL NAV`

Use these as the main execution controls once a target, path, or navigation workflow has been prepared.

Typical meaning:

- `START NAV`: begin the selected navigation action
- `PAUSE NAV`: temporarily stop progression
- `CANCEL NAV`: abort the current navigation task

Exact behavior may depend on the current mode, but from the Home tab layout these are the global run controls for navigation actions.

## Edit Mode

From the `Home page edit mode` screenshot, pressing `EDIT` changes the screen into map-editing mode. The top row changes into edit tools such as:

![Home Page Edit Mode](images/home-tab/home-page-edit-mode.png)

- `LOAD MAP`
- `2D MAP`
- `DOTTED`: Toggles a simplified grid-based representation, now featuring rendering presets (Balanced, Quality, Speed).
- `STITCH`: Opens the Map Stitching toolset to merge a secondary map into the current base map.
- `LAYOUTS`
- `PARAM`

The left toolbar changes into drawing and zone tools.

Edit mode is used to create or modify:

- zones
- action points
- paths
- headings
- map rules

Use edit mode only when you intend to modify map-related data.

## Creating A Normal POI Or Zone

From the image `Create New Zone (Normal Point) Step 1 Click on the map Step 2 Give a Name Optional Advanced add a stop timer in that poi robot stays there for that time step 3 save`, the flow is:

![Create New Zone](images/home-tab/create-new-zone.png)

1. Enter `EDIT` mode.
2. Choose the tool for a new normal point.
3. Click on the map where the point should be created.
4. Enter the point name.
5. Optionally set the advanced stop timer.
6. Save the point.

The stop timer is useful when the robot should pause at that POI for a defined amount of time.

Examples:

- waiting point
- inspection point
- pause before a human interaction zone

## Creating A POI Action Point

From the image `POI Action point Step 1 Click on the map Step 2 Give a name`, the basic flow is:

![POI Action Point Create](images/home-tab/poi-action-point-create.png)

1. Enter `EDIT` mode.
2. Choose the action-point creation option.
3. Click on the map.
4. Give the action point a name.

This creates the point, but action points usually need additional action configuration after creation.

## Configuring A POI Action Point For Docking

From the image `For POI action point this is the settings for docking algo after giving the template in recognition tab come here and link that and set the Pre point and what action to perform`, the action-point setup can be linked to docking behavior.

![POI Action Point Docking Settings](images/home-tab/poi-action-point-docking-settings.png)

The workflow is:

1. Create the POI action point.
2. Prepare the recognition template in the recognition tab first.
3. Open the action-point settings.
4. Link the required template.
5. Set the `Pre point`.
6. Select the action to perform.

This is the operator-side setup for docking-related POIs. It allows the saved action point to carry behavior instead of being only a navigation marker.

## Drawing And Editing Paths

From the image `Draw a new Path, here you can set path attributes, draw new paths edit existing paths. etc`, the path editor is used to:

![Draw New Path](images/home-tab/draw-new-path.png)

- draw new paths
- edit existing paths
- set path attributes
- manage saved route structure

Common operator workflow:

1. Enter `EDIT`.
2. Open the path drawing tool.
3. Select or create the path you want to work on.
4. Add path points on the map.
5. Adjust path attributes.
6. Save the path.

Use this when you want repeatable navigation routes rather than one-time destination commands.

## Viewing Saved Objects

From the `Objects Saved in Current Template` screenshot, the `OBJECTS` tab on the right side shows:

![Objects Saved In Current Template](images/home-tab/objects-saved-in-current-template.png)

- saved zones
- saved paths

For each saved zone, the panel shows:

- name
- x/y position
- heading
- edit button
- action button
- delete button

For each saved path, the panel shows:

- path name
- path type
- extra action buttons for managing the path

This panel is the fastest place to inspect existing saved map objects without searching manually on the map.

## Map Rules

From the `Set Map Rules, Here you can add areas which are restricted or speed zones` screenshot, the `Map Rules` panel is a guided 3-step workflow.

![Set Map Rules](images/home-tab/set-map-rules.png)

### Step 1: Type

Choose the rule type:

- `No Entry`
- `Caution`
- `Speed`

### Step 2: Shape

Choose the region shape:

- `Rectangle`
- `Polygon`

### Step 3: Action

Then choose:

- `Draw on map`
- `Manage`

Use map rules when you need to mark restricted areas or speed-limited areas directly on the map.

## Parameters

From the provided screenshots, the `PARAM` button opens a parameter screen with multiple tabs:

- `NAV2 PARAMS`
- `ROBOT PARAMS`
- `TOPIC CONFIG`
- `CONTROLS`
- `SAFETY`

### Nav2 Params

From `Parameters Tab ( nav2 params )`, this page is used for navigation-related tuning. It now features **Motion Tuning Quick Cards** for high-level control:

- **Cruise Speed**: Primary forward speed limit in m/s.
- **Turn Speed**: Reduces aggressive cornering when lowered.
- **Forward Acceleration**: Softens starts and slows ramp-up.
- **Forward/Turn Deceleration**: Controls braking feel and stop sharpness.

These controls automatically synchronize with `nav2_params.yaml`, `robot.yaml` (for teleop defaults), and the live ROS parameter server. The page also includes:

- footprint mode
- robot radius
- padding
- footprint polygon
- advanced parameter tree

This area is powerful and should be changed carefully.

### Topic Config

From `Parameters Tab ( topic config params )`, this page shows the configured topic and endpoint bindings for items such as:

![Parameters Topic Config](images/home-tab/parameters-topic-config.png)

- battery
- cmd_vel
- localization
- map
- robot_pose
- speed
- actions
- diagnostic topics

Use this page when the UI is connected to the wrong ROS topics or when a deployment needs topic remapping.

## Practical Examples

### Send The Robot To A Saved Point

1. Confirm connection and robot status.
2. Click `FREE NAV`.
3. Select a saved POI from the list.
4. Click `START NAV` if required by the workflow.
5. Watch speed, localization, and robot status in the right panel and bottom bar.

### Drive Manually For A Short Adjustment

1. Click `MOVE`.
2. Lower the speed slider.
3. Drag the joystick gently.
4. Release the control as soon as the alignment is complete.

### Recover From Bad Localization

1. Check the localization value in the overview panel.
2. Click `RELOC`.
3. Select `Manual` or `Auto` depending on the situation.
4. Confirm the pose and localization improve before starting navigation again.

### Prepare A Shelf Workflow

1. Open `SHELF`.
2. Turn the detector on.
3. Wait for valid shelf geometry.
4. Confirm the right target is detected.
5. Commit only after the geometry looks stable.

## Operator Cautions

- Do not use manual control in crowded areas unless it is part of a supervised test.
- Do not change Nav2 or topic configuration unless you understand the effect.
- Do not commit shelf actions while the detector is off or unstable.
- Do not rely only on the map labels; always confirm status from the overview and bottom status strip.
- If localization is poor, relocate before starting navigation.

## Unclear Or Needs Verification

The screenshots were enough to document the visible workflow, but these items still need confirmation from a live system or product owner:

- exact meaning of `MAR` in the relocate menu
- whether `START NAV` is always required after selecting a free-nav or path target
- exact difference between some edit tools such as `2D MAP` and `LAYOUTS`
- the full operator policy for `COMMIT` in shelf controls
- whether all users should access `PARAM`, or only advanced users

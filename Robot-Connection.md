# Robot Connection

<p align="center">
  <b>Current connection flow for the desktop manager, wired service access, and wireless network setup.</b>
</p>

<p align="center">
  <a href="User-Manual">
    <img src="https://img.shields.io/badge/Back%20to-User%20Manual-blue?style=for-the-badge">
  </a>
  <a href="Home">
    <img src="https://img.shields.io/badge/Back%20to-Wiki%20Home-green?style=for-the-badge">
  </a>
</p>

---

## What changed

The desktop app is no longer just a thin launcher.

It now works as a robot connection manager that can:

- store multiple robot entries
- probe robot status before opening a workspace
- open `/user`, `/editor`, or `/dev`
- show network status and delay
- scan available Wi‑Fi from the robot side
- connect the robot to Wi‑Fi
- switch an interface between DHCP and static IPv4 mode

---

## Quick connection flow

1. Start the robot web stack so `zone_web_ui` is available on port `5000`.
2. Open the desktop app and add or select the robot IP.
3. Choose the target page:
   - `/user` for viewer operation
   - `/editor` for map and configuration work
   - `/dev` for admin control
4. Open the workspace.
5. Confirm the robot card shows live status such as map, localization, and network delay.
<br>
<img src="images/home-tab/other-images/Quick Connection Flow.png" alt="Quick Connection Flow" style="max-width: 500px; width: 100%; border: 1px solid #333; border-radius: 4px;">
<br>

---

## Viewer, editor, and admin access

- `Viewer` opens directly and does not require login.
- `Editor` requires a valid user account with editor-or-higher access.
- `Admin` requires a valid user account with admin-or-higher access.

If you log in through the access portal, the backend redirects you to the correct workspace for your role.

---

## Wired service-network connection

Use this when first reaching a robot or when preparing wireless settings.

1. Connect the PC to the robot service/debug Ethernet port.
2. Put the PC on the `192.168.192.xxx` subnet.
3. The common robot-side service address is `192.168.192.5`.
4. Add that IP in the desktop manager and open the advanced configuration view.

This wired path is typically used before switching to the robot wireless IP.

---

## Wireless setup from advanced configuration

### Standard Wi‑Fi join flow

1. Open the advanced configuration panel for the selected robot.
2. Open the **Wireless Network Card Configuration** tab.
3. Click **Refresh** to load current network state.
4. Click **Scan Wi‑Fi** to fetch nearby access points reported by the robot.
5. Select the target SSID, enter the password, and click **Connect**.
6. Refresh again after connection completes.
7. Note the wireless IP shown for the robot.
8. Disconnect the service cable, move the PC onto the same network, and reconnect to that wireless IP from the desktop manager.

### DHCP mode

Use DHCP when the site network assigns addresses automatically.

- Keep DHCP enabled for the target interface.
- Join the wireless network.
- Refresh status and note the assigned wireless IP.
- Reconnect to that IP after leaving the service network.

### Static IP mode

Use static mode when the site network requires a fixed address.

1. Get the static IP, subnet mask, and gateway from the site network owner.
2. In advanced configuration, disable DHCP for the target interface.
3. Enter the static IPv4 values.
4. Click **Write**.
5. Refresh status and confirm the interface now reports the configured address.
6. Reconnect to that address after leaving the service network.

---

## External wireless client note

If the robot uses an external wireless client instead of the built-in wireless card:

- connect the robot by the service network first
- bring the external client onto the field network
- make sure the client Ethernet output is plugged into the controller port intended for uplink traffic
- then reconnect using the IP shown by the active network interface

The exact physical port can depend on the controller hardware used in the robot.

---

## What the desktop app is calling

The desktop app queries the robot backend for:

- `/api/next/network/status`
- `/api/next/network/wifi/scan`
- `/api/next/network/wifi/connect`
- `/api/next/network/interface/configure`
- `/api/next/network/wifi/enabled`

Those routes are served by `zone_web_ui.py` and delegated into `ros_bridge.py`.

---

## Troubleshooting

### The robot shows up but does not open a page

- make sure `zone_web_ui` is running
- make sure the selected page is valid: `/user`, `/editor`, or `/dev`
- verify the robot IP and port

### Wi‑Fi scan returns nothing

- confirm the robot-side wireless interface is enabled
- refresh network status first
- make sure the robot actually has a wireless card or supported wireless uplink path

### Viewer works but editor or admin does not

- confirm the account exists in the SQLite users table
- confirm the user role is high enough for the route you are opening
- editor needs editor-or-higher
- admin needs admin-or-higher

### The robot connected to Wi‑Fi but the PC still cannot reach it

- make sure the PC has switched to the same network
- reconnect using the wireless IP reported by the robot
- if using static mode, confirm the subnet and gateway values are correct

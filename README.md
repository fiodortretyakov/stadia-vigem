# Stadia-ViGEm

Xbox 360 controller emulation for Stadia controller. Supports controllers connected via USB & bluetooth. Supports multiple devices and vibration (wired only). Forked from Mi-ViGEm (https://github.com/grayver/Mi-ViGEm) by grayver.
Xbox 360 controller emulation driver is provided by ViGEm (https://github.com/ViGEm/ViGEmBus), by Benjamin Höglinger.

## Requirements
- Windows 11 (should work on Windows 7-10 also)
- ViGEm bus installed (can be downloaded [here](https://github.com/ViGEm/ViGEmBus/releases))

## How it works
Stadia-ViGEm program at start scans for Stadia Controllers and then proxies found Stadia Controllers to virtual Xbox 360 gamepads (with help from ViGEmBus). Also Stadia-ViGEm subscribes to system device plug/unplug notifications and rescans for devices on each notification.
All found devices are displayed in the tray icon context menu. Manual device rescan can be initiated via the tray icon context menu.

## Capture and Assistant buttons
These two buttons have no Xbox 360 counterpart, so they send keyboard shortcuts instead, set per game in `stadia-vigem.ini` next to the executable (see [the example](stadia-vigem/stadia-vigem.ini)). The file is read on every press, so changes apply at once. A button can also have a second shortcut for holding it (`CaptureHold`, `AssistantHold`); the plain one is then sent on a short press. The value `Screenshot` saves a PNG of the screen to the Screenshots folder (it works in games that block the Windows key, unlike Win+PrintScreen). The example takes a screenshot on a short Capture press and sends F9 when Capture is held for 1 second, and in Prey maps quick save (Capture, F5) and quick load (Assistant held for 1 second, F9). A game's own section replaces `[default]`; without a matching section, both buttons do nothing.

## Double input
Stadia-ViGEm creates a virtual Xbox 360 controller which results in double input issues when some applications will read input from both the virtual and the real Stadia controller.

For a game that supports the Stadia controller itself, add `VirtualPad=off` to its section in `stadia-vigem.ini` (for example `[Brotato.exe]`): while that game is in the foreground, the virtual controller stays at rest and the game reads only the real one. This needs no driver, so it also works where HidHide is not available (Windows on ARM).

To hide the real controller from every application instead, install [HidHide](https://github.com/ViGEm/HidHide) and configure it as follows:
 - Open HidHide Configuration Client
 - On Applications tab:
   - Click "+" button
   - Browse to the Stadia-ViGEm executable you normally use (Stadia-ViGEm-x86.exe, Stadia-ViGEm-x64.exe or Stadia-ViGEm-arm64.exe)
 - On Devices tab:
   - Tick box next to the Stadia controller entry (wired controllers are named "Google LLC Stadia Controller rev. A" & bluetooth controllers are named "HID-compliant game controller")
   - Tick "Enable device hiding" at the bottom of the window
 - Reboot your PC

After this, only Stadia-ViGEm will be able to see the real controller. Note: This means that whenever Stadia-ViGEm isn't running, the controller will not be able to control anything on your PC.

## Thanks to

grayver, the developer of Mi-ViGEm that makes up 95% of this program.

This project is inspired by following projects written on C#:
- https://github.com/irungentoo/Xiaomi_gamepad
- https://github.com/dancol90/mi-360

Thanks to following libraries and resources:
- https://github.com/libusb/hidapi for HID implementation
- https://github.com/zserge/tray for lightweight tray app implementation
- https://www.flaticon.com/authors/freepik for application icon

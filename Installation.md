# Installation

**Requirements:** macOS 15 or newer; a Flydigi Apex 4 on a USB-C cable or through its charging base (2.4 GHz receiver).

## 1. The app

1. Download `SpaceStation-<version>.dmg` from the [Releases page](https://github.com/uiltonlopes/flydigi-space-station-mac/releases).
2. Open it and drag **Space Station** onto the **Applications** folder shown next to it.
3. Launch it from Applications. Release builds are Developer ID signed and notarized by Apple, so no warning appears.

## 2. The helper (XInput mode)

Out of the box the controller is in **XInput** mode and Apple's own Xbox driver owns it. To configure it the app uses a small privileged helper that borrows the USB interface only while a command runs.

1. **Settings → Privileged helper → Install helper**.
2. macOS opens *Login Items & Extensions*: allow **SpaceStationHelper** and enter your password once.
3. Back in the app, press the refresh icon on the device card. Firmware and battery appear.

You approve it once; afterwards there is no password prompt.

## 3. XInput or DInput?

| | XInput (default) | DInput |
|---|---|---|
| Games see | an Xbox controller | a generic gamepad |
| Configuration | through the helper | directly, no helper |
| LCD upload | yes, cable only | no |
| Live view of paddles / Fn | only while capturing a key | always |
| Keyboard/mouse mapping of buttons | no (the pad hides them) | yes |

Switch from the **Mode** row on the device card or **Settings → USB mode**. The controller re-enumerates; the app reconnects by itself.

## Uninstall

Delete `Space Station.app`. To remove the helper first: **Settings → Privileged helper → Remove helper**, or in Terminal `sudo launchctl bootout system/com.uiltonlopes.spacestation.helper`.

## Safety

Everything the app writes (lighting, profiles, macros, screen, firmware) uses the same commands Space Station uses, verified on real hardware. Firmware updates only run over the cable with the battery above 40 %.

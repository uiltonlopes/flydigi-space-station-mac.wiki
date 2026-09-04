# Firmware Update

The app checks Flydigi's servers when the controller connects and shows a badge on the device card when a newer main-chip firmware exists.

**Settings → Firmware Update → Update to x.y.z.w.** Requirements: USB cable (never the receiver), battery at least 40 %, the helper installed when in XInput mode.

What happens: the image is downloaded and verified, the controller switches to update mode, the image is written (about 15 seconds, progress bar), the controller restarts on its own, comes back and the app switches it back to XInput and re-checks. Profiles, lighting and the screen animation are kept.

Keep the cable connected the whole time. If the controller does not come back within 30 seconds, unplug and replug it; the app tells you which version it reports.

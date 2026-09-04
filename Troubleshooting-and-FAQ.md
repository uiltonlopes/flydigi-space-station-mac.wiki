# Troubleshooting and FAQ

**The device card says "waiting for the controller".** The charging base's receiver is connected but the pad is off. Press Home on the controller; it appears by itself.

**Battery shows 0 % right after turning the controller on.** The receiver reports 0 for a few seconds after power-on; the app re-reads it automatically.

**"Helper not installed" or the helper never appears.** Open *System Settings → General → Login Items & Extensions* and allow **SpaceStationHelper**. If it still fails after a reinstall, run `sudo launchctl bootout system/com.uiltonlopes.spacestation.helper` in Terminal and install again from Settings.

**Games don't see my paddles / Fn.** That is normal in XInput mode: Apple's Xbox driver does not expose them. The app still lets you capture and map them.

**The LCD upload does nothing over the charging base.** The receiver does not forward screen data. Use the cable, in XInput mode.

**Gyro → mouse doesn't move.** Apply the profile with *Mapping to: Mouse* (the controller only streams motion when the profile asks for it), be in DInput mode, and grant the Accessibility permission. The status line under the sensitivity sliders tells you which is missing.

**A keyboard-mapped button does nothing.** Buttons mapped to the keyboard only work in DInput mode; switch from the device card.

**Which lighting modes exist?** Default, Steady, Breathing, Gradient and Off — the same the Apex 4 offers in Space Station.

**How do I report a bug?** Open an issue with the template; attach the log from **Settings → Log → Export log…** and say which USB mode and connection you use.

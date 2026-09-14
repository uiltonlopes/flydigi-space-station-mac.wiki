# Troubleshooting and FAQ

**The device card says "waiting for the controller".** The charging base's receiver is connected but the pad is off. Press Home on the controller; it appears by itself.

**Nothing is found while Steam is running.** Steam takes exclusive ownership of some controllers over USB (seen on the Vader 5 Pro). Quit Steam and reconnect the pad.

**Battery shows 0 % right after turning the controller on.** The receiver reports 0 for a few seconds after power-on; the app re-reads it automatically.

**"Helper not installed" or the helper never appears.** Open *System Settings → General → Login Items & Extensions* and allow **SpaceStationHelper**. In the app, *Settings → Privileged helper → Install helper* opens that screen for you.

**The helper is installed but the controller is not recognised in XInput.** Since 0.2.2 the app says so instead of waiting forever ("macOS did not start the helper"). Try *Settings → Privileged helper → Repair helper* first. If the helper still does not start, macOS's background-items database is holding a stale record for it and the kernel keeps refusing the helper. Resetting that database fixes it:

1. In Terminal run `sfltool resetbtm` and enter your password.
2. Restart the Mac.
3. Open Space Station, *Settings → Privileged helper → Install helper*, and approve it in Login Items.

The reset clears the background-item approvals of **every** app, so other apps may ask for approval again. DInput mode works without the helper in the meantime.

**Games don't see my paddles / Fn.** That is normal in XInput mode: Apple's Xbox driver does not expose them. The app still lets you capture and map them.

**The LCD upload does nothing over the charging base.** The receiver does not forward screen data. Use the cable, in XInput mode.

**Gyro → mouse doesn't move.** Apply the profile with *Mapping to: Mouse* (the controller only streams motion when the profile asks for it), be in DInput mode, and grant the Accessibility permission. The status line under the sensitivity sliders tells you which is missing.

**A keyboard-mapped button does nothing.** Buttons mapped to the keyboard only work in DInput mode; switch from the device card.

**Which lighting modes exist?** Default, Steady, Breathing, Gradient and Off — the same the Apex 4 offers in Space Station.

**How do I report a bug?** Open an issue with the template; attach the log from **Settings → Log → Export log…** and say which USB mode and connection you use.

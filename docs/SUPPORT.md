# Flight Dynamics support

## No vibration

Confirm the PXN 2119 Pro is connected, its physical vibration switch is on, and its standard HID controls work in Windows. Close any vendor vibration utility before starting the companion. Verify that Flight Dynamics shows the controller, the flight is loaded, and the feedback session is active. Check that master intensity and channel levels are not zero and the desired effect is enabled. Use the short Test Intensity function only with simulator feedback stopped; close MSFS and the vendor utility. If a STOP command fails, switch vibration OFF or unplug the device.

## Landing feedback feels weak or is absent

Check enabled landing effects, master/channel values, and the most recent landing output status. A detected event may still be limited by the experimental motor duty protection. The controller provides vibration rather than physical stick force. Attach the log covering the landing, including the seconds leading up to it. Do not deliberately cause extreme impacts outside simulation.

## Automatic startup

Windows startup is a per-user opt-in Run entry. It does not require an administrator or service. Enable both startup options if you want automatic detection from Windows sign-in; MSFS detection alone requires the companion to be open. The app detects FlightSimulator.exe, waits for the compatible joystick and retries initial connection if necessary. Manual Stop suppresses auto-feedback until the simulator exits or the option is toggled. A completed session is not restarted automatically after motor output has occurred. Disable Windows startup before removing or moving the app; re-enable at its new location. Windows Startup Apps can also disable the entry.

## Report a problem

Open an issue and attach the relevant timestamped file from `FlightDynamics/logs/`. The current managed naming format is `FlightDynamics_YYYYMMDDTHHMMSS.ffffffZ_unique.log`. Review the log for private data before posting it. Include reproduction steps, version, Windows build, simulator version, aircraft, device and effect settings. If the app cannot create a log because the directory is read-only, include the displayed error and extract to a writable folder instead.

Managed logs rotate to retain the latest 50 files, including size-based rotations around 1 MiB. Archive any log you want to retain elsewhere. Legacy and unrelated files are not pruned automatically. No telemetry or logs are uploaded automatically.

## Security and distribution

Keep the complete extracted portable folder together. Do not bypass SmartScreen or disable antivirus; confirm provenance and verify the release hash if one is supplied. The executable is currently unsigned. This is an independent simulation utility, not certified training software. Stop use if the device is hot or exhibits abnormal behavior.

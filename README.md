<p align="center"><img src="assets/banner.png" alt="Flight Dynamics — Microsoft Flight Simulator Companion" width="900"></p>
<h1 align="center">Flight Dynamics</h1>
<p align="center"><strong>Feel the flight.</strong><br>Runway bumps, turbulence, and touchdown through your PXN 2119 Pro in Microsoft Flight Simulator 2020.</p>
<p align="center"><img alt="Version 0.26" src="https://img.shields.io/badge/version-0.26-129BC5?style=flat-square"> <img alt="Windows x64" src="https://img.shields.io/badge/platform-Windows%20x64-263B4B?style=flat-square"> <img alt="MSFS 2020" src="https://img.shields.io/badge/simulator-MSFS%202020-129BC5?style=flat-square"></p>
<p align="center"><a href="https://github.com/hamzaulhaq/Flight-Dynamics/releases/tag/v0.26"><strong>Download v0.26 for Windows</strong></a> · <a href="#quick-start">Quick start</a> · <a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#from-a-crash-to-a-companion">The story</a> · <a href="https://github.com/hamzaulhaq/Flight-Dynamics/issues">Report an issue</a></p>

<p align="center"><img src="assets/flight-deck.png" alt="Flight Dynamics flight deck" width="840"></p>
<p align="center"><em>Actual application interface with simulated telemetry.</em></p>

## Quick start

[**Download the Windows x64 Portable ZIP**](https://github.com/hamzaulhaq/Flight-Dynamics/releases/download/v0.26/FlightDynamics-v0.26-Windows-x64-Portable.zip) · [Release notes](https://github.com/hamzaulhaq/Flight-Dynamics/releases/tag/v0.26)

**Requirements:** Windows x64 (Windows 10 tested during development), MSFS 2020 and PXN 2119 Pro (`11FF:0847`). Windows 11 and other hardware/simulators are not yet verified.

1. Download `FlightDynamics-v0.26-Windows-x64-Portable.zip` from [the v0.26 release](https://github.com/hamzaulhaq/Flight-Dynamics/releases/tag/v0.26). Do not download GitHub's automatic source archive as the application.
2. Extract the entire folder somewhere writable. Keep `FlightDynamics.exe` and `_internal` together. No separate Python installation is needed for the compiled release.
3. Close the PXN vibration utility. If its DLL causes a simulator crash, use the vendor's supported uninstall/repair method; verify ordinary joystick controls still work.
4. Connect the PXN, switch vibration ON, open `FlightDynamics.exe`, load a flight in MSFS and click **Start Flight**.
5. Use Settings to enable auto-start if desired. Click **Stop Feedback** or press **Esc** to stop. If output does not stop, switch vibration OFF or unplug the controller.

Start with default response (60%) and engine feedback OFF; reduce intensity to suit your hardware. Profiles save automatically. To auto-start feedback from Windows sign-in, enable both startup switches. Manual Stop prevents automatic restart during the same simulator session. Disable Windows startup before moving or deleting the folder.

## Features

<p align="center"><img src="assets/architecture.svg" alt="SimConnect to effect engine to motor safety and USB HID" width="900"></p>

Flight Dynamics reads MSFS telemetry through SimConnect, interprets changes in aircraft motion and sends local USB HID vibration commands. It does not modify simulator files or rely on the problematic vendor vibration DLL.

| Flight condition | Feedback |
| --- | --- |
| Paved runway / rough terrain | Actual acceleration-based bumps, adjusted for reported surface type; no random runway seams. |
| Smooth cruise | Quiet by default. |
| Turbulence / gusts | Irregular responses to available flight telemetry. |
| Stall / overspeed / gear movement | Dedicated warning and mechanical effects. |
| Touchdown / hard landing | Prioritized impact, bounce handling and settling; hard landings use the strongest tested command at full settings. |
| Engine (optional) | Low-priority RPM-related soft bursts. |

This is **vibration-based haptic feedback, not true force feedback**. It enhances immersion without claiming to reproduce control forces or certified aircraft motion.

## Screenshots

Native aviation-style gauges, live aircraft and surface indicators, adjustable intensity and response, independent channel command controls, automatic profiles, adaptive motor protection, a startup splash and Gaming Performance Mode. Optional Windows sign-in launch and automatic feedback when MSFS is detected are available in Settings; both are off by default. Unlimited sessions, local diagnostics and no cloud account.

<details><summary><strong>View the v0.26 Flight Deck, Effects, Hardware and Settings</strong></summary>

<p align="center"><img src="assets/flight-deck-standby.png" alt="Flight Deck waiting for Microsoft Flight Simulator" width="760"></p>

<p align="center"><img src="assets/effects.png" alt="Effects configuration" width="760"></p>
<p align="center"><img src="assets/hardware.png" alt="Hardware and calibration" width="760"></p>
<p align="center"><img src="assets/settings.png" alt="Settings including startup and engine options" width="760"></p>
</details>

<details><summary><strong>View startup screen, About and hardware reference photos</strong></summary>

<p align="center"><img src="assets/startup.png" alt="Startup splash" width="680"></p>
<p align="center"><img src="assets/about.png" alt="About Flight Dynamics" width="760"></p>
<p align="center"><img src="assets/fd-logo.png" alt="Flight Dynamics logo" width="140"> <img src="assets/fd-app-icon.png" alt="Flight Dynamics app icon" width="140"></p>
<p align="center"><img src="hardware-reference/pxn-control-diagram.jpg" alt="PXN controller diagram" width="600"></p>
<p align="center"><img src="hardware-reference/pxn-control-reference-red.jpg" alt="Additional controller reference" width="430"></p>

Hardware photos are supplied reference material, not additional supported-device claims. Rights remain with their respective owners. GUI renders use simulated telemetry/device state where applicable.
</details>

## From a crash to a companion

**I was looking for a crash fix. I ended up building a flight simulator companion.**

My PXN 2119 Pro worked in Windows, but the original PXN vibration utility caused MSFS 2020 to crash on my setup. Windows identified `EZFRD64.dll` and access violation `0xc0000005`. Removing the conflicting software restored normal joystick controls, but vibration was lost. Instead of patching the simulator, I decided to investigate the controller itself.

Using **Wireshark and USBPcap**, I captured the official utility's USB traffic, isolated vibration reports, identified the correct HID collection and compared changing command fields. Small diagnostic scripts replayed observed commands directly; repeated physical tests helped eliminate heartbeat-like output, map two vibration channels and identify a stronger landing command. What began as troubleshooting became a standalone, telemetry-driven desktop application.

<p align="center"><img src="hardware-reference/pxn-2119-pro.jpg" alt="PXN 2119 Pro joystick and throttle" width="400"></p>

| USB investigation | Initial capture | Channel calibration |
| --- | ---: | ---: |
| Captured packets | 37,882 | 51,494 |
| Matching vibration reports | 667 | 8,372 |
| Unique command combinations | 13 | 293 |

<p align="center"><img src="assets/calibration.svg" alt="Physical A–H calibration ratings" width="820"></p>

Calibration ratings reflect perceived vibration, not measured motor power. The lowest usable reference became the basis for optional engine feedback; the stronger combined command became the hard-landing reference. [Read the detailed USB investigation and engineering notes.](docs/ENGINEERING.md)

## Documentation and support

| Guide | What it covers |
| --- | --- |
| [Engineering notes](docs/ENGINEERING.md) | HID investigation, physical calibration, and effect design |
| [Troubleshooting](docs/SUPPORT.md) | Controller setup, feedback, automatic startup, and diagnostic logs |



Having a problem? [Open a GitHub Issue](https://github.com/hamzaulhaq/Flight-Dynamics/issues) with your version, Windows/MSFS version, aircraft, controller, settings, reproduction steps and **the relevant log from `FlightDynamics/logs/`**.

Each application launch creates a separate UTC timestamped log. The newest 50 managed files are retained, rotating the oldest; long sessions also rotate around 1 MiB. Review logs for private details before posting. Profiles remain in `FlightDynamics/profiles/`. Neither is uploaded automatically.

[Read troubleshooting instructions.](docs/SUPPORT.md)

## Developer & credits

**Hamza Ul Haq — Aircraft Maintenance Engineering background.** My practical aviation training spans Cessna 152/172, Beechcraft King Air 350 and Bonanza G36, and supervised Airbus A320 maintenance exposure. That experience inspired me to distinguish runway movement, rough surfaces, turbulence and landing shocks, rather than simply making the controller vibrate. The project combines aviation knowledge, USB research, physical testing and software development.

**Developed with the support of [BitSecure Networks](https://bsn.bitsecure-networks.workers.dev/)** — an IT and technology services initiative focused on network infrastructure, firewall and systems administration, cybersecurity-oriented solutions, technical support and software development.

Thanks to the technologies that made this possible: SimConnect, PXN hardware, Wireshark/USBPcap, Python, Tkinter, HIDAPI, Pillow and PyInstaller.

<sub>Independent application; not affiliated with Microsoft, Asobo Studio or PXN. Not certified for flight training. Motor limits are experimental; continuous vibration is not thermally validated. Stop if the controller becomes hot or behaves abnormally. The v0.26 portable archive includes a compiled Windows x64 executable. Live Windows, simulator and controller behavior for this build remain unverified. The EXE is unsigned; never disable Windows security protections. © 2026 BitSecure Networks. All rights reserved. Application source is not distributed under an open-source licence; third-party rights remain intact.</sub>

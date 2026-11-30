# Behind Flight Dynamics

[Back to overview](../README.md)

## Engineering story

### Why I built Flight Dynamics

I wanted to use my PXN 2119 Pro in Microsoft Flight Simulator 2020 without losing the sensation of aircraft movement. The original PXN Flight Joystick V3.0 utility could activate vibration during its own test, but in my setup the simulator crashed when the legacy vibration component was loaded. Windows crash diagnostics identified `FlightSimulator.exe`, the faulting module `EZFRD64.dll` (version 1.0.0.1), and exception `0xc0000005` (access violation).

Removing the conflicting vendor software allowed MSFS to launch again, and ordinary joystick axes and buttons remained available. The trade-off was losing the vendor's vibration path inside the simulator. A conventional force-feedback bridge also did not detect a force-feedback joystick in my setup. Rather than patch MSFS, replace its files, or keep loading an incompatible legacy DLL, I investigated whether the controller could be driven independently through its existing USB HID interface.

This is the motivation behind Flight Dynamics: **retain ordinary simulator controls while providing a separate, telemetry-driven vibration layer.** The failure was observed on my own system; it is not a claim that every PXN installation or all vendor driver versions fail.

### The hardware

<p align="center"><img src="../hardware-reference/pxn-2119-pro.jpg" alt="PXN 2119 Pro joystick and throttle" width="400"></p>
<p align="center"><em>PXN 2119 Pro hardware reference — the joystick and separate throttle arrangement.</em></p>

The controller exposes more than one HID collection. Device enumeration and Windows HID capability inspection were used to identify the correct joystick collection instead of sending output to the mouse or keyboard collections. The inspected device reports USB vendor ID `11FF`, product ID `0847` and the product string `PXN-F19`.

<p align="center"><img src="../hardware-reference/pxn-control-diagram.jpg" alt="PXN joystick and throttle controls diagram" width="620"></p>
<p align="center"><img src="../hardware-reference/pxn-control-reference-red.jpg" alt="Reference diagram of joystick and throttle controls on a PXN variant" width="440"></p>

<sub>Hardware illustrations supplied as reference material; their rights remain with the respective owners. The red hardware illustration is a visual reference, not evidence of compatibility with a different device.</sub>

### USB research with Wireshark and USBPcap

The investigation was carried out against my own physical controller. I used Wireshark with USBPcap to record USB transfers while the official PXN utility exercised the vibration functionality. I isolated the device after connection, separated outbound interrupt transfers from input traffic, and compared the output reports against the vibration being felt at the controller.

The process involved identifying the correct USB device and endpoint, inspecting report lengths, comparing repeated packets, isolating bytes that changed when vibration settings changed, and locating the explicit motor-stop report. I then wrote small direct-HID diagnostic utilities to replay selected observed commands, confirm that vibration could be produced without the original utility, and verify that the STOP command worked. The early tests exposed heartbeat-like output, which required further work on repeat timing and effect duration rather than simply switching a motor on and off.

A second capture exercised both adjustable channels. This provided the evidence required to expand beyond a small set of previously tested weak/strong commands.

| Capture evidence | Initial research | Full channel investigation |
| --- | ---: | ---: |
| Captured packet records | 37,882 | 51,494 |
| Matching vibration output reports | 667 | 8,372 |
| Unique matching report combinations | 13 (including STOP) | 293 |

These counts come from filtering the original captures for the observed seven-byte vibration-report format on outbound endpoint `0x02`, rather than counting all USB traffic as vibration traffic. USB bus/device addresses were session-specific. Raw captures are not published here because they may contain unrelated USB traffic or identifiers.

### Decoding and physical calibration

The outgoing USB payload observed in the capture used seven bytes. Windows HID writes required a leading zero report-ID byte for the unnumbered output report, producing the eight-byte structure used by the companion. Two payload fields varied independently. Captured command values extended up to hexadecimal `FE` (254), with an explicit zero-output report.

A controlled A–H comparison was performed with short 1.2-second tests and rest periods. The physical ratings were recorded by feel on a 0–5 scale. This demonstrated a low-command dead zone, a usable soft reference, individual-channel output and a stronger combined output.

<p align="center"><img src="../assets/calibration.svg" alt="A–H physical calibration ratings" width="850"></p>

| Test | Channel fields | Observed feel |
| --- | --- | --- |
| A — 5% command | `0C 00` | 0/5 |
| B — 10% command | `19 00` | 0/5 |
| C — 20% command | `33 00` | 1/5 |
| D — 40% command | `66 00` | 2/5 |
| E — Channel 1 maximum | `FE 00` | 3/5 |
| F — Channel 2 maximum | `00 FE` | 2/5 |
| G — strong reference | `CC FE` | 4/5 |
| H — both maximum | `FE FE` | 5/5 |

The calibration established an ordered set of perceived responses, not a laboratory measurement of torque, acceleration or electrical power. Intermediate command combinations are scaled in software and have not all been physically validated. The two fields can be adjusted independently, but their exact physical left/right motor assignment has not been established. No unverified increase above the observed maximum is required.

## How it works

<p align="center"><img src="../assets/architecture.svg" alt="Architecture: SimConnect telemetry, effect engine, output control and USB HID" width="900"></p>

### From simulator data to vibration

SimConnect supplies ground contact, ground velocity and body-axis vertical acceleration. Optional telemetry provides surface type, vertical speed, wind, stall/overspeed warning, indicated airspeed, gear position, aircraft title and engine data. The effect engine maintains a moving acceleration baseline and evaluates changes relative to it, so steady movement alone does not produce artificial ground bumps. Surface sensitivity modifies the response to actual acceleration changes, rather than generating vibration from the surface label alone.

Landing events are detected through the airborne-to-ground transition. Near-contact acceleration changes and available descent-rate telemetry help distinguish stronger impacts. A bounded landing impulse can survive a brief bounce instead of being immediately cancelled when the aircraft becomes airborne again. At default output levels, a normal landing uses the physically tested G reference; a hard landing uses H for a short maximum stage, followed by a strong stage and settling vibration. Lower user intensity/channel settings also scale these effects. Motor protection can still limit the output if the duty budget is exhausted.

Airborne effects are driven by available acceleration, wind, warning and gear signals. They are approximations of aerodynamic events, not measurements of true control forces. Smooth cruise is quiet when engine feedback is disabled and no event is detected. Optional engine feedback uses first-engine RPM and combustion state, with short protected bursts and the lowest effect priority; continuous motor operation is not yet thermally validated.

### Engineering for real-world constraints

- A dedicated vibration worker separates effect timing from desktop rendering.
- Telemetry loss, invalid data, pause and Stop requests lead to a motor-off command while the device remains reachable.
- Adaptive protection uses separate weak/strong and total rolling duty budgets, with some capacity reserved for landing. Recovery depends on accumulated output, rather than a mandatory fixed global cooldown.
- Gaming Performance Mode reduces minimized rendering and display-only data requests. Feedback-critical telemetry remains active.
- The desktop interface exposes effect toggles, intensity/channel adjustments, response sensitivity, a short intensity test, and landing diagnostics.
- All settings and managed logs are local. The application does not require a cloud account or send logs automatically.


## Validation and known limitations

Physical controller tests confirmed replay of observed vibration reports, STOP behavior, separate adjustable command fields and the A–H perceived-strength ordering. Earlier live MSFS sessions exercised surface detection, ground bumps, airborne effects and touchdown detection. A diagnostic flight log recorded 55 measured bumps, 35 light-turbulence events, 31 heavy-turbulence events, four touchdown events, two hard-landing events and 1,753 motor writes. That investigation identified landing truncation during bounces and cooldown interference, informing the current design. Those figures are from a development flight, not a benchmark of the public release.

The current v0.26 source passed simulated normal/hard landing output tests, 10,000 randomized command-range checks, profile migration tests, mocked Windows startup registration and simulator detection, and 55-launch log retention plus rotation/concurrent logging tests. GUI checks used 1366×768 and 1920×1080 virtual displays. The v0.26 portable archive includes a compiled Windows x64 executable. Windows login startup, live auto-detection, real v0.26 gameplay and thermal behavior remain unverified for this build.

Motor-protection thresholds are experimental software safeguards, not manufacturer-certified thermal ratings. Continuous vibration is not validated, and an exhausted duty budget can suppress even a landing event. Stop if the device becomes hot, behaves abnormally, or fails to stop. Intensity percentages are command values, not physical force. Aircraft-specific telemetry and exact surface information may differ across aircraft and scenery; unavailable optional telemetry may disable the affected feature. Aircraft thumbnails are shown only when a matching installed asset is available. MSFS 2024 and other controllers have not been validated. No universal FPS or RAM benchmark is claimed.


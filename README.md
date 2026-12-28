# DualSense Studio 5.5 Standard — Guided controller test

An unofficial, free, portable Windows 10/11 x64 utility for Sony DualSense and DualSense Edge controllers.

[**Download DualSense Studio 5.5 Standard for Windows x64**](https://github.com/guessmynameBG/DualSense-Studio/releases/download/v5.5/DualSense_Studio_v5.5_Windows.zip) · [Release notes and assets](https://github.com/guessmynameBG/DualSense-Studio/releases/tag/v5.5)

![DualSense Studio 5.5 Standard — themes, controller overview and guided tests](DualSense_Studio_v5.5_Demo.gif)

*Animated preview of the actual 5.5 Standard interface: six background themes, DualSense / Edge previews, and guided vibration and trigger checks. No physical controller is connected; no hardware results are simulated.*

## Screenshots — 5.5 Standard

![DualSense Studio 5.5 Standard — controller overview](DualSense_Studio_v5.5_Overview.png)

![DualSense Studio 5.5 Standard — step-by-step vibration test](DualSense_Studio_v5.5_Vibration_Test.png)

[Appearance and language settings](DualSense_Studio_v5.5_Appearance.png) · [Guided test welcome](DualSense_Studio_v5.5_Guided_Test.png) · [Adaptive trigger check](DualSense_Studio_v5.5_Adaptive_Triggers.png) · [DualSense Edge overview](DualSense_Studio_v5.5_Edge.png) · [Stick diagnostics](DualSense_Studio_v5.5_Stick_Diagnostics.png)

## Language support

![DualSense Studio 5.5 Standard in six languages](DualSense_Studio_v5.5_Languages.png)

English, Français, Deutsch, Русский, Italiano and Español. Choose **Settings → Appearance → Language**. The language is remembered. The guided test and HTML reports use the selected language. Driver errors and device names may remain in their original wording; the technical clipboard support report uses English.

## What's new in 5.5

- Start the full guided test or jump directly to vibration or adaptive triggers from the welcome screen.
- Follow one large instruction at a time with a 13-step checklist, progress, and explicit Back, Next, Skip, Retry and Finish early controls.
- Input activity is marked when observed; every button, stick direction and L2/R2 movement has a clear visual status. Missing inputs are not automatically diagnosed as faulty.
- Output checks use a large Run button and a countdown. Mark YES – WORKED only when you actually feel, hear or see the output; NO – DID NOT WORK records a user-observed failure. Driver errors remain separate.
- Final summary separates passed, failed, command errors, skipped, unavailable and unchecked. Copy results or save an HTML report. Reports preserve the model recorded during the test, even after disconnection. Bluetooth compatibility vibration remains available as a secondary check, not as evidence of individual motor results.


## Bluetooth improvements from 5.4

- **Quick tests:** select Vibration & trigger tests, then choose Vibration check or Trigger check from the guided-test welcome screen. The Overview vibration button tests both channels. Output controls are bounded and STOP cancels an active test.
- **Bluetooth diagnostics:** show selected input driver, transport when reported, recent full reports, and SDL rumble capability. Prefer the verified Sony HIDAPI device over duplicate Windows input paths; enable PS5 extended reports before initialization.
- **Compatibility vibration:** explicit legacy vibration test using the same Sony HIDAPI connection for a bounded two-second pulse. Try this only if the normal test is not felt. This is a diagnostic alternative, not a guarantee of physical output.
- If neither test works, use Copy test results, including the driver status and error, and compare with USB. Changing enhanced Bluetooth reports can affect non-SDL DirectInput apps until the controller is power-cycled.

## Test improvements from 5.3

- **Direct vibration tests:** independent low- and high-frequency commands at 75% for 2 seconds, independent of profile gain. The guided test pauses game/audio-reactive rumble so it cannot override the diagnostic pulse. Stop output or leave the test to stop it. A command accepted by SDL is not proof of actual vibration.
- **Clear guided results:** instructions for every button, each stick direction, trigger pull/release, touchpad, gyro and accelerometer. Observed input is green; missing observations are incomplete, not automatic hardware faults.
- **Physical outputs:** direct vibration, adaptive trigger resistance, lightbar and mute lamp checks. The speaker and microphone checks guide users to USB audio controls and back. Explicit Pass (observed), Fail (not observed), Skipped, Not checked and Command rejected statuses. Only report a physical pass if you actually felt, heard or saw it.
- **Local reports:** include each output's result and command feedback. The report header now identifies Standard. Existing history and settings remain in their previous folders.
- Grouped navigation, 2D controller previews, backgrounds, Disconnect and prior features remain available.


## System requirements

| Component | Requirement |
| --- | --- |
| Operating system | Windows 10 or Windows 11, 64-bit x64 |
| Processor | Intel or AMD processor compatible with Windows x64 |
| Display | Minimum app window 1100 × 700. Recommended desktop resolution 1440 × 900 or higher |
| Storage | About 12 MiB extracted. Allow 25 MiB for the ZIP and extraction, plus space for saved reports |
| Graphics | Integrated graphics are sufficient for the 2D interface. A software rendering fallback is included |
| Controller | Sony DualSense or DualSense Edge via a USB data cable or Bluetooth. The interface opens without a controller |
| Optional features | USB audio connection for speaker and microphone tests. Existing ViGEmBus installation for Xbox 360 emulation only. A browser opens saved HTML reports |

No additional driver is required for native controller mode. Studio does not bundle or install ViGEmBus. No separate minimum RAM or CPU speed has been measured.

## Download and run

1. Download the [Windows ZIP](https://github.com/guessmynameBG/DualSense-Studio/releases/download/v5.5/DualSense_Studio_v5.5_Windows.zip).
2. Close earlier versions and extract the entire ZIP into a new folder.
3. Launch `DualSenseStudio.exe`. Keep `SDL2.dll`, `assets` and `licenses` beside the executable.

Existing profiles are shared with 5.1 and 5.2. Back up the DualSense Studio folder under `%APPDATA%/Teodor` before testing. Keep your previous working version as a fallback.

This is an unsigned Windows build. Automated checks and preview rendering use a Linux test host. Physical USB and Bluetooth behavior still needs verification on Windows. [Test results](DualSense_Studio_v5.5_Test_Results.txt).

## Build from source

Download the [5.5 Standard source archive](https://github.com/guessmynameBG/DualSense-Studio/releases/download/v5.5/DualSense_Studio_v5.5_Source.zip). See the included BUILD.md for dependencies, build steps and verification. Third-party notices are included in both ZIP archives under `licenses/` and `assets/FONT_LICENSE.txt`.

## Features introduced in 5.2

- Grouped Controller, Gaming, Diagnostics and Settings sidebar, with remembered compact mode.
- Save and compare local HTML test reports and print or save PDF in your browser.
- Classic 2D DualSense and DualSense Edge views, six themes and custom images.

## Features introduced in 5.1

- **Disconnect button:** release the selected controller from Studio after confirmation, stop trigger effects, rumble, mouse modes, audio tests and Xbox emulation.
- **Bluetooth disconnect:** for a positively identified Sony controller and exact verified Bluetooth address, request a targeted Windows link disconnect without removing pairing or switching off the Bluetooth adapter. Windows link state is checked where possible; this does not guarantee physical controller power-off.
- **USB:** releases Studio's access only; the USB cable still supplies power. Reconnect using the PS button and **Find controller**. Automatic scanning pauses after a deliberate disconnect.
- For v5.1, Windows x64 cross-compilation, regression tests and preview rendering passed. Actual Bluetooth disconnect and physical USB behavior still require Windows hardware testing.

## Features introduced in 5.0

- **Appearance:** six built-in themes and custom PNG/JPG/BMP backgrounds, with adjustable dimming.
- **Touchpad and gyro mouse:** optional Windows cursor control, gyro activation while L1 is held, and an emergency stop; off by default.
- **Audio-reactive vibration:** WASAPI system-output loopback drives ordinary low/high-frequency rumble, with adjustable intensity. This is not native HD audio haptics. Audio stays local to the app.
- **Sensor report monitor:** observed gyro report frequency, average interval and variation; not USB bus polling rate or end-to-end latency.
- **Full controller test:** guided input checks and manual pass/fail confirmation of physical lightbar, trigger, vibration, speaker and microphone output.
- **Startup & support:** optional Windows startup and privacy-conscious copyable bug-report details, plus a GitHub issue link.

## Previous features retained

- USB speaker and microphone testing (4.1), battery and charging status, independent lightbar controls, adaptive triggers, vibration and input diagnostics.
- Stick rest diagnostics and suggested virtual Xbox dead zone; customizable virtual Xbox button mapping; optional automatic game profiles.
- Selectable controller case colors (visual approximations), saved per controller when a usable identifier is available, and DualSense Edge preview.
- Optional Xbox 360/XInput emulation using an existing ViGEmBus installation.

[Older releases and their original screenshots](https://github.com/guessmynameBG/DualSense-Studio/releases)

The DualSense photograph is by Chris Woodrich, CC BY-SA 4.0. The Edge photograph is by Sonson2, CC0 1.0; see the included `licenses/Controller_Photo.txt`. DualSense and Xbox names refer to compatibility only. This independent project is not affiliated with or endorsed by Sony or Microsoft.

## Report bugs and suggest features

Please [open a GitHub issue](https://github.com/guessmynameBG/DualSense-Studio/issues) with your app and Windows versions, controller type, USB/Bluetooth connection, steps to reproduce, and any relevant screenshots. Use the app's Copy bug report details feature if helpful. Feedback is welcome!

## Support this project

DualSense Studio is free to download. If you enjoy using it and would like to support future development, you can make a voluntary contribution of any amount via [Revolut](https://revolut.me/teodorbqm8). Thank you for your support!

Scan the QR code with your phone to open the payment page:

[![Revolut payment QR code](revolut-qr.png)](https://revolut.me/teodorbqm8)

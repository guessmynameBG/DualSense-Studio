# DualSense Studio 5.2 Standard — Liquid Glass

An unofficial, free, portable Windows 10/11 x64 utility for Sony DualSense and DualSense Edge controllers.

[**Download DualSense Studio 5.2 Standard for Windows x64**](https://github.com/guessmynameBG/DualSense-Studio/releases/download/v5.2/DualSense_Studio_v5.2_Windows.zip) · [Release notes and assets](https://github.com/guessmynameBG/DualSense-Studio/releases/tag/v5.2)

![DualSense Studio 5.2 Standard grouped navigation preview](DualSense_Studio_v5.2_Preview.png)

*Interface preview rendered without a connected controller.*

## What's new since 5.1

- **Grouped sidebar.** Open Controller, Gaming, Diagnostics or Settings to see related tools. Overview stays visible. Select the DualSense heading to switch to icons. Studio remembers the open group and compact mode.
- **Test reports.** Open Diagnostics → Full controller test, finish the checks, then select Test reports. Save an HTML report, reopen the history or compare results for the same controller label and model. Use your browser to print or save a PDF. Reports stay on your PC.
- **Classic interface.** The 2D DualSense and DualSense Edge previews, six backgrounds, custom images, Disconnect, game profiles, adaptive triggers and vibration controls are retained.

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

1. Download the [Windows ZIP](https://github.com/guessmynameBG/DualSense-Studio/releases/download/v5.2/DualSense_Studio_v5.2_Windows.zip).
2. Close earlier versions and extract the entire ZIP into a new folder.
3. Launch `DualSenseStudio.exe`. Keep `SDL2.dll`, `assets` and `licenses` beside the executable.

Existing profiles are shared with 5.1. Back up the DualSense Studio folder under `%APPDATA%/Teodor` before testing. Keep your previous working version as a fallback.

This is an unsigned Windows build. Automated checks and preview rendering use a Linux test host. Physical USB and Bluetooth behavior still needs verification on Windows.

## Build from source

Download the [5.2 Standard source archive](https://github.com/guessmynameBG/DualSense-Studio/releases/download/v5.2/DualSense_Studio_v5.2_Source.zip). See the included BUILD.md for dependencies, build steps and verification. Third-party notices are included in both ZIP archives under `licenses/` and `assets/FONT_LICENSE.txt`.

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

![DualSense Studio — background themes demonstration (v5.0)](DualSense_Studio_v5.0_Themes.gif)

*Animated v5.0 interface preview with sample controller data.*

[5.1 controller overview](DualSense_Studio_v5.1_Preview.png) · [Appearance settings](DualSense_Studio_v5.0_Appearance.png) · [Older releases](https://github.com/guessmynameBG/DualSense-Studio/releases)

The DualSense photograph is by Chris Woodrich, CC BY-SA 4.0. The Edge photograph is by Sonson2, CC0 1.0; see the included `licenses/Controller_Photo.txt`. DualSense and Xbox names refer to compatibility only. This independent project is not affiliated with or endorsed by Sony or Microsoft.

## Report bugs and suggest features

Please [open a GitHub issue](https://github.com/guessmynameBG/DualSense-Studio/issues) with your app and Windows versions, controller type, USB/Bluetooth connection, steps to reproduce, and any relevant screenshots. Use the app's Copy bug report details feature if helpful. Feedback is welcome!

## Support this project

DualSense Studio is free to download. If you enjoy using it and would like to support future development, you can make a voluntary contribution of any amount via [Revolut](https://revolut.me/teodorbqm8). Thank you for your support!

Scan the QR code with your phone to open the payment page:

[![Revolut payment QR code](revolut-qr.png)](https://revolut.me/teodorbqm8)

# DualSense Studio 5.1 — Liquid Glass

An unofficial, free, portable Windows 10/11 x64 utility for the Sony DualSense and DualSense Edge controllers.

![DualSense Studio — background themes demonstration (v5.0)](DualSense_Studio_v5.0_Themes.gif)

*Animated interface preview rendered from the actual application with sample controller data. Open Appearance, select a background, and return to Overview.*

[New 5.1 controller overview with Disconnect button](DualSense_Studio_v5.1_Preview.png) · [Appearance settings](DualSense_Studio_v5.0_Appearance.png)

## What's new in 5.1

- **Disconnect button:** release the selected controller from Studio after confirmation, stop trigger effects, rumble, mouse modes, audio tests and Xbox emulation.
- **Bluetooth disconnect:** for a positively identified Sony controller and exact verified Bluetooth address, request a targeted Windows link disconnect without removing pairing or switching off the Bluetooth adapter. Windows link state is checked where possible; this does not guarantee physical controller power-off.
- **USB:** releases Studio's access only; the USB cable still supplies power. Reconnect using the PS button and **Find controller**. Automatic scanning pauses after a deliberate disconnect.
- Windows x64 cross-compilation, regression tests and preview rendering passed. Actual Bluetooth disconnect and physical USB behavior still require Windows hardware testing.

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

## Download and run

Download [DualSense Studio 5.1 for Windows x64](DualSense_Studio_v5.1_Windows.zip), extract the entire archive into a new folder, then launch `DualSenseStudio.exe`. Keep `SDL2.dll`, `assets`, and `licenses` beside the executable. No driver is required for native mode. Xbox emulation requires ViGEmBus, which is not bundled or installed automatically.

Automated host tests passed, including address validation, conservative transport detection, manual reconnection, background persistence, mouse modes, audio band separation, sensor reporting and controller testing. Physical Windows testing of Bluetooth disconnect, WASAPI, mouse input, USB/Bluetooth reporting, image selection and startup is still needed. Keep your previous working version as a fallback. See [test results](TEST_RESULTS.txt) and the [Bulgarian guide](README_BG.txt).

## Build from source

Download the [complete 5.1 source archive](DualSense_Studio_v5.1_Source.zip). See [BUILD.md](BUILD.md) for dependencies, build steps and verification. Third-party notices are included in both ZIP archives under `licenses/` and `assets/FONT_LICENSE.txt`.

The DualSense photograph is by Chris Woodrich, CC BY-SA 4.0. The Edge photograph is by Sonson2, CC0 1.0; see the included `licenses/Controller_Photo.txt`. DualSense and Xbox names refer to compatibility only. This independent project is not affiliated with or endorsed by Sony or Microsoft.

## Report bugs and suggest features

Please [open a GitHub issue](https://github.com/guessmynameBG/DualSense-Studio/issues) with your app and Windows versions, controller type, USB/Bluetooth connection, steps to reproduce, and any relevant screenshots. Use the app's Copy bug report details feature if helpful. Feedback is welcome!

## Support this project

DualSense Studio is free to download. If you enjoy using it and would like to support future development, you can make a voluntary contribution of any amount via [Revolut](https://revolut.me/teodorbqm8). Thank you for your support!

Scan the QR code with your phone to open the payment page:

[![Revolut payment QR code](revolut-qr.png)](https://revolut.me/teodorbqm8)

# DualSense Studio 4.0 — Liquid Glass

An unofficial, free, portable Windows 10/11 x64 utility for the Sony DualSense and DualSense Edge controllers.

![DualSense Studio 4.0 interface preview](DualSense_Studio_v4.0_Preview.png)

*Interface preview rendered with sample controller data.*

## What's new in 4.0

- **Stick diagnostics:** three-second rest test, center offset, RMS and peak readings, with a suggested dead zone for Xbox emulation. Not a hardware calibration or definitive fault diagnosis.
- **Button mapping:** customize or disable virtual Xbox button assignments, including touchpad click; preview virtual Xbox output and save mappings to profiles.
- **Game profiles:** optional automatic switching based on the foreground game's executable, with manual profile restoration and protection for unsaved changes.
- **Appearance:** selectable case colors with per-controller persistence when an identifier is available, plus a separate DualSense Edge preview. Case colors are visual approximations and do not change the physical lightbar.
- All previous battery monitoring, independent lightbar controls, adaptive triggers, vibration, input diagnostics and optional Xbox 360 emulation remain available.

## Download and run

Download [DualSense Studio 4.0 for Windows x64](DualSense_Studio_v4.0_Windows.zip), extract the entire archive into a new folder, then launch `DualSenseStudio.exe`. Keep the included `SDL2.dll`, `assets`, and `licenses` beside the executable. No driver is required for native mode. Xbox emulation and actual button remapping in games require an existing ViGEmBus installation; the driver is not bundled or installed automatically.

Automated host tests passed, including profile migration, remapping and stick diagnostics. Actual Windows hardware testing is still needed for drift readings, foreground-app switching, USB/Bluetooth reconnect, ViGEmBus remapping/rumble and lightbar output. Keep your previous working version as a fallback. See [test results](TEST_RESULTS.txt) and the [Bulgarian guide](README_BG.txt).

## Build from source

Download the [complete 4.0 source archive](DualSense_Studio_v4.0_Source.zip). See [BUILD.md](BUILD.md) for dependencies, build steps and verification. Third-party notices are included in both ZIP archives under `licenses/` and `assets/FONT_LICENSE.txt`.

The DualSense photograph is by Chris Woodrich, CC BY-SA 4.0. The Edge photograph is by Sonson2, CC0 1.0; see the included `licenses/Controller_Photo.txt`. DualSense and Xbox names refer to compatibility only. This independent project is not affiliated with or endorsed by Sony or Microsoft.

## Report bugs and suggest features

Please [open a GitHub issue](https://github.com/guessmynameBG/DualSense-Studio/issues) with your app and Windows versions, controller type, USB/Bluetooth connection, steps to reproduce, and any relevant screenshots. Feedback is welcome!

## Support this project

DualSense Studio is free to download. If you enjoy using it and would like to support future development, you can make a voluntary contribution of any amount via [Revolut](https://revolut.me/teodorbqm8). Thank you for your support!

Scan the QR code with your phone to open the payment page:

[![Revolut payment QR code](revolut-qr.png)](https://revolut.me/teodorbqm8)

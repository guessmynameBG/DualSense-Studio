# DualSense Studio 3.1 — Liquid Glass

An unofficial, portable Windows 10/11 x64 utility for the Sony DualSense controller.

![DualSense Studio interface preview](screenshot.png)

*Version 3.0 interface preview rendered with sample controller data.*

## Features

- Interactive controller overview with button, stick, trigger and touchpad indicators
- Battery level estimate and charging status (USB or Bluetooth)
- Input, motion, calibration, adaptive trigger, vibration and independent lightbar controls
- Optional virtual Xbox 360/XInput controller using an existing ViGEmBus installation
- User-controlled profiles and effect reset

## What’s new in 3.1

Independent lightbar control: LED changes and animated modes no longer require adaptive trigger effects to be enabled. Includes status and retry handling for LED commands.

## Download and run

Download [DualSense Studio 3.1 for Windows x64](DualSense_Studio_v3.1_Windows.zip), extract the entire archive into a new folder, then run `DualSenseStudio.exe`. Keep `SDL2.dll`, `assets` and `licenses` beside the executable. No driver is required for native mode. Xbox emulation requires ViGEmBus, which is not bundled or installed automatically.

The executable is a cross-compiled Windows x64 build. Unit tests and UI previews passed, but testing of the physical controller, Bluetooth, battery status and ViGEmBus on Windows is still required. Keep your previous version as a fallback. See [test results](TEST_RESULTS.txt) and the [Bulgarian guide](README_BG.txt).

## Build from source

Download the [complete 3.1 source archive](DualSense_Studio_v3.1_Source.zip). See [BUILD.md](BUILD.md) for dependencies, build steps and verification. The battery-enabled SDL library is built from SDL2 source using the included patch script. Third-party notices are included in both ZIP archives under `licenses/` and `assets/FONT_LICENSE.txt`.

The controller photograph is by Chris Woodrich, CC BY-SA 4.0; see the included `licenses/Controller_Photo.txt`. DualSense and Xbox names refer to compatibility only. This independent project is not affiliated with or endorsed by Sony or Microsoft.


## Support this project

DualSense Studio is free to download. If you enjoy using it and would like to support future development, you can make a voluntary contribution of any amount via [Revolut](https://revolut.me/teodorbqm8). Thank you for your support!


Scan the QR code with your phone to open the payment page:

[![Revolut payment QR code](revolut-qr.png)](https://revolut.me/teodorbqm8)

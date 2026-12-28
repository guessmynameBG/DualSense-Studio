# DualSense Studio 5.5 Standard — guided controller test

5.5 Standard retains the Bluetooth diagnostics and makes Full controller test a clear, one-check-at-a-time guided workflow, with five additional interface languages.

## What’s new in 5.5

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

- **Multilingual interface:** English, Français, Deutsch, Русский, Italiano and Español. Choose Settings → Appearance → Language; the selected language is remembered. The guided test, status labels and local HTML reports use the selected language. Windows driver errors, device names, custom user labels and the technical clipboard support report may retain their original wording.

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

Download **DualSense_Studio_v5.5_Windows.zip** for the app. **DualSense_Studio_v5.5_Source.zip** is for developers.

Close earlier versions, extract the complete Windows ZIP to a new folder and run **DualSenseStudio.exe**. Keep SDL2.dll, assets and licenses beside the executable. Existing profiles are shared with 5.1 and 5.2. Back up the DualSense Studio folder under %APPDATA%/Teodor before testing.

This is an unsigned Windows build. Automated checks and preview rendering use a Linux test host. Physical USB and Bluetooth behavior still needs verification on Windows.

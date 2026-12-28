# DualSense Studio 5.2 Standard

Version 5.2 keeps the classic 2D controller view from 5.1 and adds grouped navigation and local test reports.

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

Download **DualSense_Studio_v5.2_Windows.zip** for the app. **DualSense_Studio_v5.2_Source.zip** is for developers.

Close earlier versions, extract the complete Windows ZIP to a new folder and run **DualSenseStudio.exe**. Keep SDL2.dll, assets and licenses beside the executable. Existing profiles are shared with 5.1. Back up the DualSense Studio folder under %APPDATA%/Teodor before testing.

This is an unsigned Windows build. Automated checks and preview rendering use a Linux test host. Physical USB and Bluetooth behavior still needs verification on Windows.

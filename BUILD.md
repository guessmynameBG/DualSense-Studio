# DualSense Studio v3.1 - source and verification
Windows x64 portable application. This is an original UI using Dear ImGui/SDL2.
The optional ViGEmBus transport uses the public ViGEmClient headers from
https://github.com/nefarius/ViGEmClient at commit b66d02d57e32cc8595369c53418b843e958649b4 (MIT).
Only the protocol declarations are bundled. The driver is not included.
Windows-native build: Linux x86_64, bash, curl, tar, sha256sum,
g++ and an SDL2 2.x shared library for the Linux preview.
Run `bash fetch_deps.sh`, `bash build_sdl.sh`, `bash build.sh`, `bash test.sh`.
Sources of dependency archives and SHA-256 are in fetch_deps.sh.
SDL2 was rebuilt from the exact SDL 2.32.10 release source, altered by
patch_sdl.py to capture the battery status byte within the existing Sony
HID report parser and provide the battery export plus a forced LED resend export. All public
exports of the original Windows SDL2.dll are present. No new HID reader,
system service or kernel driver is used. Raw reads older than four seconds
are unavailable; the standard SDL2 report range remains the fallback.
The 3.1 patch uses the same SDL driver's normal LED handler to bypass the
five-second duplicate-color cooldown on explicit retries. It does not construct
separate raw HID packets, open extra device handles, or alter driver rumble state.
The percent is the midpoint estimate of the reported 10% interval.
The UI uses app-local compositing and gradients, not OS-level blur.
The actual Midnight Black photograph by Chris Woodrich is CC BY-SA 4.0
(see licenses/Controller_Photo.txt); its asset is displayed using a UI mask.
Output: portable/DualSenseStudio.exe, portable/SDL2.dll, assets, licenses.
The app uses an embedded PerMonitorV2 DPI manifest. UI text and vector
geometry are redrawn at the window-dependent scale, rather than enlarging bitmaps.

## Verification
- Cross-compiled PE32+ Windows x64 executable.
- Verified SDL-emulated controller input, effect packets, reset, profile storage.
- Verified independent Lightbar color changes without trigger output, animation, send failure/retry, and independent trigger disable.
- Verified all valid raw battery buckets, charging, fully charged, unknown, and legacy fallbacks.
- Verified 15 standard Xbox button bit mappings, trigger ranges, signed axes,
  Y-axis inversion, dead zone and disconnect neutral report.
- Rendered all six UI tabs at 1920x1080 and checked layout; additional
  1280x720 check. Windows live testing is still required, especially the new SDL DLL and physical battery reports.
- The worker isolates driver IO, starts only on user command, requests target
  removal on stop/disconnect, and uses a neutral report for stale input.
- Direct ViGEmBus IOCTL communication and game vibration forwarding compile,
  but are not verified with a Windows kernel driver or real controller here.
- No physical controller hiding or background service; double input is possible.
- Windows acceptance: verify native USB/BT, joy.cpl virtual Xbox, digital and
  analog input, vibration in an XInput game, disable/re-enable, unplug/reconnect,
  existing ViGEm driver or missing-driver error, and safe application exit.

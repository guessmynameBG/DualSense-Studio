# DualSense Studio v5.0 - source and verification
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

## Appearance update in 3.2
- Uses SDL_GameControllerGetSerial, vendor and product ID for a stable local
  per-controller profile when available. Identifiers are normalized and hashed.
  Missing identity is not treated as an individual persistent device.
- SDL does not provide a standard shell color property. Presets and custom
  RGB are user-selected, or initialized from an explicit edition name if present.
- The controller body preview is independent of the physical LED output.
  Standard and Edge use different real photographs with digital color masks;
  finishes and original button colors are approximate.
- No changes to the previously successful 3.1 SDL2.dll, Lightbar or Xbox code.
- Added tests for distinct controllers, serial normalization, persistence,
  explicit names and model defaults, missing serial, custom color and image masks.
- 1280x720 previews verified for white, red and Edge. Hardware reconnect,
  exact USB/BT serial identity, and Windows persistence require user testing.

## Changes in 4.0
- Three-second hands-off stick rest measurement, raw input mean, RMS and peak,
  suggested shared Xbox radial dead zone. Invalidated if the connected
  controller changes, sampling is interrupted, too few readings are obtained,
  or motion exceeds the defined threshold. No hardware recalibration.
- Remap 15 standard physical buttons plus the touchpad click to 15 Xbox
  destinations or disabled, preserving physical input and raw UI indicators.
  Many-to-one mapping combines pressed inputs with logical OR.
- Version 2 profile format lives separately in profiles_v4.txt. Legacy
  DSSTUDIO 1 profiles are read with identity mapping. Profile writes stage
  the old file before replacing it and keep a backup.
- Foreground exact executable matching with optional restore of the last
  manual profile; unsaved edits pause switching. Auto mode saved locally
  (off by default); no automatic driver or effect activation.
- Darker glass interface and dedicated diagnostics and mapping pages.
- Windows foreground process functionality uses the existing query-only
  Win32 mechanism; no hooks, injection or monitoring of game contents.
- SDL2.dll is byte-identical to 3.2. Windows device and driver transport
  require on-device acceptance testing.


## Audio diagnostics in 4.1
- Explicit SDL named endpoint selection; no default-device fallback.
  Controller names are filtered and identical duplicate names are excluded.
  Keep a single controller connected; SDL names cannot verify USB HID identity.
- One 1.2-second low-level front-channel sine test, bounded level; 2/4-channel
  output only, other layouts rejected. No music, downloaded audio or extra
  audio dependencies. A separate experimental physical speaker route request
  and headphone jack route request use flag-isolated 47-byte HID effects.
- 15-second capture meter calculates RMS/peak on the capture callback;
  no raw samples persisted, no monitor/loopback, no upload. Stops on page
  departure, device loss, timeout or explicit stop.
- MISC1 physical press counter, independent lamp-only and mic mute requests;
  optional per-connection toggle (off by default); not a hardware readback.
- Existing SDL2.dll unchanged; no default system audio changes, no new driver.
- Protocol references:
  https://kernel.googlesource.com/pub/scm/linux/kernel/git/torvalds/linux.git/+/d5811e6297f3fd9020ac31f51fc317dfdb260cb0/drivers/hid/hid-playstation.c
  https://wiki.libsdl.org/SDL2/SDL_OpenAudioDevice
  https://wiki.libsdl.org/SDL2/SDL_GetAudioDeviceSpec
  https://www.playstation.com/en-gb/support/hardware/pair-dualsense-controller-bluetooth/
- Windows actual endpoint route, speaker audibility, microphone activity and
  lamp/mute acceptance are not verified with real hardware.


## Version 5.0
- Relative touchpad mouse, optional atomic touchpad click, L1-clutched
  gyroscope mouse, adjustable gain, no movement on stale gyro samples,
  Escape or Create+Options emergency stop, no auto activation.
  Uses Win32 SendInput; normal SDL controller input is not hidden.
- Audio-reactive standard rumble. User-started WASAPI shared-mode loopback
  of default multimedia render endpoint, separate worker with bounded
  PCM/float conversion and bass/high-band RMS analysis. No mic opened by
  this feature, no audio archive, all processing local. Motor gain bounded,
  stale audio becomes silence, mixes with existing XInput feedback by max.
  Does not create native audio-driven DualSense HD haptics.
- Delivered gyro report timestamp cadence, not UI frame rate or latency.
- Guided physical test state tracks exposed buttons, four directions per
  stick, trigger pull/release, gyro, accelerometer and touch. Output
  pass/fail is explicitly user-confirmed; report copies only local summary.
- Opt-in HKCU Run registration for current executable, removable; local
  single-instance mutex for 5.0. No automatic output mode startup.
- Support links to the previously published guessmynameBG/DualSense-Studio
  GitHub project; no automatic upload/post.
- Background settings persist separately; six gradients or user-selected
  PNG/JPEG/BMP via Windows Imaging Component; fit/crop, dim slider,
  fallback to default if unavailable. Image stays on local device.
- SDL2.dll is identical to 4.1. Windows EXE compiled; test host exercises
  independent logic, not the physical Windows-specific APIs.
- Microsoft documentation:
  https://learn.microsoft.com/windows/win32/coreaudio/loopback-recording
  https://learn.microsoft.com/windows/win32/api/audioclient/nf-audioclient-iaudioclient-initialize
  https://learn.microsoft.com/windows/win32/api/winuser/ns-winuser-mouseinput
  https://learn.microsoft.com/windows/win32/setupapi/run-and-runonce-registry-keys

## Version 5.1 — controller disconnect
- Added a deliberate confirmation before releasing the selected controller.
- Stops extras, virtual Xbox bridge, trigger effects and rumble before releasing SDL handle.
- Positive Sony PS5 HIDAPI Bluetooth evidence is required (SDL2 power range, not USB/unknown),
  with a strict exact 48-bit Bluetooth serial. The Windows worker queries that exact
  connected address on local radios before issuing the Microsoft disconnect IOCTL.
  It never reverses or guesses addresses, changes radio state, disables a device or removes pairing.
- Confirms Windows link state after request when possible; not physical power state.
  USB or uncertain transport releases only Studio access. Auto-scan pauses until Find controller.
- Windows-specific Bluetooth calls require hardware acceptance testing.
- References: https://learn.microsoft.com/windows-hardware/drivers/ddi/bthioctl/ni-bthioctl-ioctl_bth_disconnect_device
  https://learn.microsoft.com/windows/win32/api/bluetoothapis/nf-bluetoothapis-bluetoothgetdeviceinfo
  https://github.com/libsdl-org/SDL/blob/release-2.32.10/src/joystick/hidapi/SDL_hidapi_ps5.c

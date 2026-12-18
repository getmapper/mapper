# Changelog

All notable changes to Mapper are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and Mapper uses [semantic versioning](https://semver.org/).

## [1.0.0] — 2026-12-18 · Alpha

First public release.

### Added

- **Visual editor** for placing and binding controls directly over the
  Waydroid window.
- **Tap, Joystick, Fire and Scope** controls.
- **WASD movement** through a virtual joystick, with an optional sprint key.
- **Mouse aim** with a toggle key, sensitivity, smoothing, radius, deadzone and
  start threshold, plus a draggable aim anchor.
- **Wheel zoom**: the mouse wheel performs a smooth pinch-to-zoom, with speed,
  range and invert settings.
- **Multitouch**, so movement, aiming and actions work at the same time.
- **Named profiles** you can create, save and switch from the toolbar.
- **Signed Arch Linux package** with checksums and a published signing key.
- **First-launch setup window** that guides you through the one-time
  authorization with `mapper-setup`.

### Security

- The app runs as your desktop user. Only a small privileged launcher runs
  as root, and only for accounts authorized with `mapper-setup`.
- The Android touch server is checked against its SHA-256 checksum before it
  is deployed into Waydroid.
- No background service or daemon is installed.

### Known limitations

- Supported only on Arch Linux (x86_64) with Hyprland and Waydroid.
- Wheel zoom cannot read a game's current zoom level. Set **Full zoom range**
  to match your game.
- Some games block or restrict emulated environments and input tools.

[1.0.0]: https://github.com/getmapper/mapper/releases/tag/v1.0.0

<div align="center">

<img src="assets/branding/mapper.svg" width="170" alt="Mapper logo">

<h1>Mapper</h1>

<h3>Your games. Your controls.</h3>

<p>Custom keyboard and mouse controls for Android gaming on Linux.</p>

<p>
  <img src="https://img.shields.io/badge/status-alpha-FBB800?style=for-the-badge&labelColor=111111" alt="Status: Alpha">
  <img src="https://img.shields.io/badge/version-1.0.0-FBB800?style=for-the-badge&labelColor=111111" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/Arch_Linux-x86__64-1793D1?style=for-the-badge&logo=archlinux&logoColor=white&labelColor=111111" alt="Arch Linux x86_64">
</p>
<p>
  <img src="https://img.shields.io/badge/Hyprland-supported-58E1FF?style=flat-square&logo=hyprland&logoColor=white&labelColor=111111" alt="Hyprland supported">
  <img src="https://img.shields.io/badge/Waydroid-supported-36D399?style=flat-square&labelColor=111111" alt="Waydroid supported">
  <img src="https://img.shields.io/badge/license-proprietary_freeware-555555?style=flat-square&labelColor=111111" alt="Proprietary freeware">
</p>

<p>
  <a href="https://github.com/getmapper/mapper/releases/tag/v1.0.0"><b>Download</b></a>
  &nbsp;·&nbsp;
  <a href="#features">Features</a>
  &nbsp;·&nbsp;
  <a href="#installation">Installation</a>
  &nbsp;·&nbsp;
  <a href="#getting-started">Getting started</a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
</p>

<br>

<img src="assets/screenshots/editor.jpg" width="100%" alt="Mapper visual editor running over a game in Waydroid">

</div>

<br>

## Why Mapper?

Waydroid runs Android natively on Linux, but games still expect a touchscreen.
Mapper turns your keyboard and mouse into touch input, with a visual editor
that sits right on top of your game. Everything comes in one installable package.

<table>
<tr>
<td width="50%" valign="top">

**What you don't need**

- No Shizuku
- No nested Cage compositor
- No separate keymapping APK
- No modified Waydroid image
- No juggling Mapper's internal parts

</td>
<td width="50%" valign="top">

**What you do**

1. **Install** the signed package
2. **Authorize** once with `mapper-setup`
3. **Map** your controls in the editor
4. **Play**

</td>
</tr>
</table>

## Features

<table>
<tr>
<td width="50%" valign="top">

#### Visual editor
Place, move and bind controls directly over the game window.

#### Keyboard and mouse mapping
Assign any key or mouse button to a touch action.

#### Movement
A WASD joystick plus a configurable sprint key.

#### Multitouch
Move, aim and act at the same time.

</td>
<td width="50%" valign="top">

#### Mouse aim
Tune sensitivity, smoothing, radius, deadzone and start threshold.

#### Fire and scope
Dedicated controls you place and bind like any other.

#### Wheel zoom
Scroll the mouse wheel for a smooth pinch-to-zoom.

#### Profiles
Create, save and switch between control layouts.

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" align="center">
<img src="assets/screenshots/mouse-aim.jpg" alt="Mouse aim settings">
<br><sub><b>Precision mouse aim.</b> Drag the crosshair to move the aim anchor.</sub>
</td>
<td width="50%" align="center">
<img src="assets/screenshots/profile.jpg" alt="Profile settings">
<br><sub><b>Profiles.</b> One layout per game, switched from the toolbar.</sub>
</td>
</tr>
</table>

## Installation

> [!NOTE]
> Mapper 1.0.0 is an **alpha** release, tested on Arch Linux with Hyprland and
> Waydroid. Other distributions and desktops are not supported yet.

### Requirements

| Component | Supported |
| :-- | :-- |
| Operating system | Arch Linux, x86_64 |
| Compositor | Hyprland |
| Android environment | A working Waydroid installation |
| Python | 3.14 |

### 1. Download

Get these four files from the
[release page](https://github.com/getmapper/mapper/releases/tag/v1.0.0)
and keep them in the same folder:

```text
mapper-1.0.0-1-x86_64.pkg.tar.zst
mapper-1.0.0-1-x86_64.pkg.tar.zst.sig
mapper-signing-key.asc
SHA256SUMS
```

> [!IMPORTANT]
> Install only official, signed Mapper builds. Never disable signature
> verification to install Mapper.

### 2. Verify

Open a terminal in the download folder and check the files:

```sh
sha256sum -c SHA256SUMS
gpg --show-keys --fingerprint mapper-signing-key.asc
```

The fingerprint must match exactly:

```text
BE3A 5C2A C612 9526 74F7  AEA4 6A58 B49B 00A6 31AA
```

> [!CAUTION]
> Stop here if any checksum or the fingerprint does not match.

### 3. Install

Trust the signing key. You only need to do this once:

```sh
sudo pacman-key --add mapper-signing-key.asc
sudo pacman-key --lsign-key BE3A5C2AC612952674F7AEA46A58B49B00A631AA
```

Verify the signature and install:

```sh
sudo pacman-key --verify ./mapper-1.0.0-1-x86_64.pkg.tar.zst.sig ./mapper-1.0.0-1-x86_64.pkg.tar.zst &&
sudo pacman -U ./mapper-1.0.0-1-x86_64.pkg.tar.zst
```

### 4. First launch

Open **Mapper** from your app launcher, or run `mapper`.

The first time, Mapper asks for a one-time authorization. Open a terminal, run
the command below, then go back to Mapper and click **Retry**:

```sh
mapper-setup
```

Authorization is kept across restarts and package updates.

## Getting started

1. Open your game in Waydroid.
2. Launch Mapper. The editor appears over the game.
3. In **Edit** mode, add controls from the toolbar: **Tap**, **Joystick**,
   **Fire** or **Scope**.
4. Drag each control onto the matching on-screen button and assign a key.
5. Press <kbd>&#96;</kbd> or click **Play**.

### Default controls

| Input | Action |
| :-- | :-- |
| <kbd>&#96;</kbd> | Switch between Edit and Play |
| <kbd>F1</kbd> | Toggle mouse aim |
| <kbd>Left Shift</kbd> | Sprint, when enabled |
| <kbd>Mouse wheel</kbd> | Zoom, when enabled |

## Uninstall

```sh
sudo pacman -R mapper
```

This also removes Mapper's system authorization entries. Your layouts stay in
`~/.config/mapper/`. Delete that folder too if you want them gone.

## Feedback and security

Mapper is independently developed and in active alpha development.

- [Report a bug or request a feature](https://github.com/getmapper/mapper/issues)
- [Security policy](SECURITY.md)
- [Release history](CHANGELOG.md)

When you report a bug, include your Mapper version, your system setup
(distribution, Hyprland and Waydroid versions) and the steps to reproduce it.

## License

Mapper is proprietary freeware, free for personal, non-commercial use.
Commercial use requires a separate license.

See [LICENSE](LICENSE) and [Third-Party Notices](THIRD_PARTY_NOTICES.md).

<br>

---

<div align="center">

<img src="assets/branding/mapper.svg" width="48" alt="">

**Mapper** · Your games. Your controls.

<sub>Developed by <a href="https://github.com/x1un1">x1un1</a></sub>

</div>

# Security policy

## Supported versions

| Version | Supported |
| :-- | :-- |
| 1.0.x (alpha) | Yes |
| Older builds | No |

Security fixes are released for the latest version only.

## Reporting a vulnerability

> <img src="https://api.iconify.design/lucide/shield-alert.svg?color=%23ef4444" width="16" height="16" align="top">&nbsp; <b>Please do not report security problems in public issues.</b>

Report privately through GitHub's private vulnerability reporting:

Include as much of the following as you can:

- the Mapper version (`pacman -Q mapper`)
- your distribution, Hyprland and Waydroid versions
- what the problem is and what an attacker could do with it
- steps to reproduce, or a proof of concept

You will get a reply once the report has been reviewed. Please give it
time to be fixed before you share details publicly.

## Scope

Mapper runs one component with elevated privileges, so these areas matter most:

| In scope | Out of scope |
| :-- | :-- |
| The privileged launcher (`mapper-launch`) and broker | Games' own anti-cheat or terms of service |
| `mapper-setup` and the account authorization it creates | Bugs in Waydroid, Hyprland or other dependencies |
| Deployment of the Android touch server | Unofficial, repackaged or modified builds |
| Release signing and package integrity | Problems that need root access you already have |

## How Mapper uses privileges

- The editor and input engine run as your normal desktop user.
- A small setuid launcher starts a root broker only for accounts authorized
  with `mapper-setup`, and only from root-owned, non-writable locations.
- The broker accepts a fixed set of operations and checks the caller's
  identity with the kernel's socket credentials.
- The Android touch server is verified by SHA-256 before deployment.
- No service or daemon keeps running after Mapper closes.

## Verifying official builds

Download Mapper only from the
[official release page](https://github.com/getmapper/mapper/releases).

Every release is signed. The release signing key fingerprint is:

```text
BE3A 5C2A C612 9526 74F7  AEA4 6A58 B49B 00A6 31AA
```

Never disable signature verification to install Mapper.

## Good-faith research

Good-faith security research reported through this policy is welcome and
appreciated.

---
description: OneClient issues specific to Linux, including Wayland, fonts and GPU selection.
---

# Linux

For installing on Linux (AUR, AppImage), see [Installing and updating the launcher](installing-and-updating.md#linux-packages).

## Launcher never opens a window after installing a font

The process runs but no window appears (seen on Fedora with Wayland), or emoji and fonts break after a Fedora upgrade. A stale font cache, often after installing a large emoji font, makes font loading hang.

### Solution

Rebuild the font cache, then start the launcher again:

```
fc-cache -f
```

Run it twice if needed.

## Game window does not show on Ubuntu GNOME Wayland

The libdecor cairo plugin is missing, so the window cannot be drawn. Install it:

```
sudo apt install libdecor-0-plugin-1-cairo
```

Newer OneClient `.deb` packages install it for you.

## Launcher does not open maximized on X11

Seen on Linux Mint XFCE. The window manager drops the maximize request. Fixed in OneClient 2.16.0. Update the launcher.

## Launcher is far too big on X11

The whole launcher is drawn about twice as large and does not fit the screen. With no desktop DPI setting, the launcher works out its scale from the size your monitor reports, and some monitors report a wrong size.

Known bug, being fixed. Temporary, until the fix ships: start the launcher from a terminal with `WINIT_X11_SCALE_FACTOR=1` set. Open a support ticket with your launcher log.

## Game runs on the integrated GPU instead of the dedicated GPU

Seen on Intel iGPU + AMD Radeon laptops. Picking the dedicated GPU in the launcher did not apply, and `DRI_PRIME=1` did not work.

### Workaround

Add `DRI_PRIME=pci-0000_03_00_0` to the instance's wrapper command or environment. Use your card's PCI address (from `lspci`), with `:` and `.` replaced by `_`.

## 1.8.9: FPS capped at the refresh rate in fullscreen (Wayland, NVIDIA)

Native Wayland fullscreen with the NVIDIA driver caps FPS at the monitor refresh rate even with VSync off.

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## 26.3 freezes or logs you out on a 4 GB machine

The full 26.3 pack needs about 3 GB on its own. See [Low FPS, stutter and memory](performance-and-memory.md#how-much-ram-to-give-the-game).

## "No internet connection" in the launcher

See [Sign-in and network problems](sign-in-and-network.md#no-internet-connection-or-social-features-do-not-load).

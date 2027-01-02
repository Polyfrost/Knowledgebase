---
description: OneClient issues specific to macOS.
---

# macOS

For the "not supported on this Mac" error on Intel Macs, see [Installing and updating the launcher](installing-and-updating.md#which-download-to-pick).

## 1.8.9: menus and HUD invisible, or black screen, on macOS older than 15.4

Log line: `[gla] running pass-through because: gla does not support AppleMetalOpenGLRenderer ...`

gla (in the Performance bundle) needs macOS 15.4 or newer.

### Solution

Update macOS to 15.4 or newer. On older macOS this is a known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## 1.8.9: crash in `AppleMetalOpenGLRenderer` / `setTexture`

A native crash (SIGSEGV or SIGABRT) in `GLDContextRec::setTexture`. The OpenGL driver in older macOS versions causes it. Update macOS.

## 1.8.9: game closes ("Stopping!") when toggling sprint off

Toggle sprint is bound to Cmd. Pressing Cmd while holding W sends Cmd+W, which macOS treats as Close Window.

### Workaround

Bind toggle sprint to a key other than Cmd. An upcoming Pylon update removes the Cmd+W shortcut.

## Lag spikes on 8 GB Macs

Set RAM to 3072 MB. See [Low FPS, stutter and memory](performance-and-memory.md#how-much-ram-to-give-the-game).

## Camera feels floaty, or borderless covers the menu bar

See [Settings that look like bugs](settings-that-look-like-bugs.md).

## Lag and freezes on Apple Silicon with Intel Java

The game runs through Rosetta when the launcher picks an Intel (`x86_64`) Java that is installed on your Mac. It then freezes and stutters a lot. Seen on 26.4.

### Solution

Known bug, being fixed. Until then, open the launcher's **Settings > Java**, install an ARM64 (`aarch64`) Java 25, such as Azul Zulu 25, and use it for the instance.

## Crash at startup in `NarratorMac.setDelegate`

The game closes with `SIGSEGV` in `objc_msgSend`. macOS could not start its speech voice, and Minecraft's narrator does not check for that.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

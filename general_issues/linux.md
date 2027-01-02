---
description: Linux-specific issues such as software rendering, kernel regressions and Wayland FPS caps.
---

# Linux issues

## About 10 FPS, F3 shows `llvmpipe`

The game runs on llvmpipe (Mesa software rendering) because the GPU driver is broken or outdated.

### Solution

Update or reinstall your GPU drivers (Mesa). F3 should then show your real GPU.

## Stutter after a Fedora kernel update

Fedora kernel 7.3.7-300.fc45 has a regression that causes stutter.

### Workaround

Boot the previous kernel (7.3.6-300.fc45) until a fixed kernel ships.

## FPS capped at 240 in fullscreen on Wayland

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## Camera stops turning while keys still work

The same thing happens in other games, so it is the compositor or input setup, not the client. Check your compositor and input settings. Restarting the game sometimes helps.

## Links and "Open Pack Folder" do nothing

Clicking a link in game, **Open Pack Folder** or another button that opens a folder does nothing. It happens on 1.21.1 to 26.2 with GameMode on, which is the launcher's default.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

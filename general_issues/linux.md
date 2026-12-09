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

### Workaround

Launch with the environment variable `SDL_VIDEO_DRIVER=x11`.

## Camera stops turning while keys still work

The same thing happens in other games, so it is the compositor or input setup, not the client. Check your compositor and input settings. Restarting the game sometimes helps.

## FPS drops near lots of coral (old Intel iGPU)

Coral fans are large see-through models. Many of them overload a weak iGPU. Vanilla does the same.

### Workaround

Use a resource pack that hides coral models (for example a "No Coral FPS Boost" pack), or lower render distance.

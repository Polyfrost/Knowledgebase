---
description: Rendering issues specific to macOS, Linux, Android and Windows on ARM.
---

# macOS, Linux and other platforms

## macOS

### Can't Cmd-Tab out of fullscreen, or the game stays on top

Fullscreen Mode got set to **Exclusive** (Polydium 1.4.28 could switch it). On macOS, exclusive fullscreen minimizes on focus loss and can get stuck on the second Cmd-Tab. Exclusive gives no resolution or refresh rate gain on macOS.

**Solution:** **Video Settings > Fullscreen Mode > Borderless** (or Windowed).

### Game image freezes after switching apps in fullscreen

The game keeps running, but the picture stops updating after you return to it. Still under investigation.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

### Mouse feels floaty or laggy with VSync off

Slipstream's macOS present path drops frames when VSync is off.

Known bug. Fixed in the next Slipstream update. Restart the launcher once it is out.

### 1.8.9 menus and GUI are invisible

gla needs macOS 15.4 or newer.

**Solution:** Update macOS to 15.4 or newer. This keeps gla's FPS gain.

### 1.8.9 stutter with ColorSaturation (M1 MacBook Air)

ColorSaturation's full-screen pass at Retina resolution with uncapped FPS makes the fanless M1 Air GPU-bound, so frames come unevenly.

ColorSaturation 1.3.7 costs less FPS on 1.8.9. Update (OneClient: restart the launcher). The stutter can also happen with the effect off.

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

### Low FPS on macOS with OpenGL and gla

With gla installed, Polydium's indirect terrain drawing is slow on macOS OpenGL.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Linux

### Camera snaps back or cursor leaves the window (Wayland, Vulkan)

On Wayland compositors without fifo-v1 (for example niri), SDL falls back to XWayland and the mouse grab does not hold on Vulkan. The view moves a little and returns to the same direction. It can happen on some launches and not on others. The SDL 3.4.14 that comes with Minecraft 26.3 and newer has a mouse bug on XWayland that fits this. It is fixed in newer SDL versions.

**Workaround:** Temporary, until the fix ships: in the instance settings, set the wrapper command to:

```
env SDL_VIDEO_DRIVER=wayland
```

Open a support ticket with your latest.log so we can track it.

### Vulkan won't start after loading a resource pack (AMD, RADV)

`VK_ERROR_DEVICE_LOST`, then a SIGSEGV in `vkEndCommandBuffer`. Cause not pinned yet.

**Workaround:** Temporary, until the fix ships: switch the Graphics API to OpenGL. Open a support ticket with your latest.log so we can track it.

### Stutter on OpenGL with an old AMD GPU

Polydium's fence batching misbehaves on old AMD GPUs with Mesa radeonsi. Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it. See [Low FPS and stutter](modern-low-fps.md#low-fps-or-stutter-on-opengl-fencebatch).

## Android

### "Prefer Vulkan" falls back to OpenGL

`BackendCreationException: Device missing capabilities`

Seen on PojavLauncher / MobileGlues with a Mali GPU on 26.2. The phone GPU lacks Vulkan features that vanilla needs. This cannot be fixed on that device, and the game runs on OpenGL. A newer GPU (for example Adreno 7xx) may work.

## Windows on ARM

### Black or frozen screen after a while (Snapdragon / Adreno, Vulkan)

The game and audio keep running but the picture stops, often right after alt-tabbing. The Adreno Vulkan driver resets the GPU without reporting it, so the picture never comes back. A `swapchain out of date` line in the log is harmless.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

### Flashback's replay editor has no buttons or panels

Seen on Snapdragon laptops with ARM Java. Flashback only ships its editor files for x64 PCs. Exporting a video needs such files too.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

### "Poly+ multiplayer isn't supported on your processor"

Snapdragon PCs run the game on ARM Java, and PolyPlus has no multiplayer library for it yet. Party voice does not work either.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

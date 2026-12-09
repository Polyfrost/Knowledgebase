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

**Workaround:** Press F3+P to turn off pause on lost focus, or play windowed.

### Mouse feels floaty or laggy with VSync off

Slipstream's macOS present path drops frames when VSync is off.

**Workaround:** Turn VSync on. A fix for VSync off is being tested.

### Low FPS with a Retina or 4K display

See [Low FPS and stutter](modern-low-fps.md). Turn on **Reduce Resolution on macOS** in Sodium Extra.

### Memory grows by several GB over a session

Fixed in Polydium 1.4.34. Update (OneClient: restart the launcher).

### 1.8.9 menus and GUI are invisible

gla needs macOS 15.4 or newer.

**Solution:** Update macOS to 15.4 or newer. This keeps gla's FPS gain. Or disable gla.

### 1.8.9 stutter with ColorSaturation (M1 MacBook Air)

ColorSaturation's full-screen pass at Retina resolution with uncapped FPS makes the fanless M1 Air GPU-bound, so frames come unevenly.

**Workaround:** Turn off ColorSaturation, or cap FPS (for example 240, or turn on vsync).

## Linux

### Game and whole PC freeze, missing menu text, 0 FPS (Intel, Mesa)

Seen on Intel Iris Xe with Mesa 26.x on OpenGL, with Polydium 1.4.24 and 1.4.25. The Intel Mesa driver reads a GPU buffer before Polydium finishes copying it, which hangs the GPU.

**Workaround:** A fix is coming in the next Polydium release. Until then, set **Indirect Terrain Draws** (`glIndirectTerrain`) to off in the Polydium settings, or roll back to Polydium 1.4.23.

### Camera snaps back or cursor leaves the window (Wayland, Vulkan)

On Wayland compositors without fifo-v1 (for example niri), SDL falls back to XWayland and the mouse grab does not hold on Vulkan. OpenGL works.

**Workaround:** In the instance settings, set the wrapper command to:

```
env SDL_VIDEO_DRIVER=wayland
```

Or use OpenGL.

### Vulkan won't start after loading a resource pack (AMD, RADV)

`VK_ERROR_DEVICE_LOST`, then a SIGSEGV in `vkEndCommandBuffer`. Cause not pinned yet.

**Workaround:** Switch the Graphics API to OpenGL.

### Stutter on OpenGL with an old AMD GPU

Polydium's fence batching misbehaves on old AMD GPUs with Mesa radeonsi. Add `-Dpolydium.disable=FenceBatch` to the JVM arguments, or use Vulkan. See [Low FPS and stutter](modern-low-fps.md).

### Vulkan can be faster

Switching to Vulkan gave about +50 FPS for an NVIDIA user on Linux. See [Rendering settings and how-tos](settings-and-how-to.md#switch-between-vulkan-and-opengl).

### 1.8.9: "Unable to access address of buffer" on every server join

`Unable to access address of buffer`

On Linux with Java 16 or newer, 1.8.9's old networking library fails on every read, so you disconnect.

**Solution:** Install Sarcio 1.2.0 or newer. It ships a fixed version.

## Android

### "Prefer Vulkan" falls back to OpenGL

`BackendCreationException: Device missing capabilities`

Seen on PojavLauncher / MobileGlues with a Mali GPU on 26.2. The phone GPU lacks Vulkan features that vanilla needs. This cannot be fixed on that device, and the game runs on OpenGL. A newer GPU (for example Adreno 7xx) may work.

## Windows on ARM

### Black or frozen screen after a while (Snapdragon / Adreno, Vulkan)

The game and audio keep running but the picture stops, often right after alt-tabbing. The Adreno Vulkan driver resets the GPU without reporting it, so the picture never comes back. A `swapchain out of date` line in the log is harmless.

**Workaround:** Switch the Graphics API to OpenGL until a fix ships.

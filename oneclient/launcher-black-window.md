---
description: Fixes for the OneClient launcher window being black, blank, laggy, missing text or covered in specks.
---

# Launcher window is black or blank

These problems are in the launcher's own window, not the game. They come from the launcher's OpenGL renderer on some GPUs. The fix for all of them is to switch the launcher to another renderer with the `FREYA_RENDERER` environment variable.

## Black or blank window, or no window at all

The launcher opens, but the window stays black or blank, or no window shows. This mostly happens on Windows with an AMD Radeon integrated GPU (for example Radeon 780M), often on laptops that also have an NVIDIA GPU. It has also been seen on some AMD Radeon RX 6000 desktops. The launcher picks a bad display format on these drivers.

A launcher fix is confirmed in a test build and comes in a later release. Until then, use the workaround.

### Workaround

1. Close the launcher fully. Check the system tray, or end it in Task Manager.
2. Press Win+R and run:

   ```
   cmd /c setx FREYA_RENDERER vulkan
   ```
3. Open the launcher again.

If the window is still black, run `cmd /c setx FREYA_RENDERER software` instead and reopen the launcher. Software mode works but the launcher is laggy.

On a laptop with an NVIDIA GPU, you can also force the launcher onto the NVIDIA GPU instead: Windows Settings > System > Display > Graphics, set OneClient to High performance (or use NVIDIA Control Panel).

## Flickering specks or ghost cursors

The launcher shows flickering specks near the Launch button, or speckles and ghost cursors when maximized. Seen on laptops with an Intel UHD GPU plus an NVIDIA GPU. A launcher fix is confirmed in a test build and comes in a later release.

### Workaround

Run `setx FREYA_RENDERER vulkan` in Command Prompt, then restart the launcher.

If the specks only show when the window is maximized, you can instead set `"window_frame_fix": false` in the launcher settings file and restart the launcher.

## No text in the launcher

Icons and the logo show, but all labels are blank. This happens on old ATI/AMD GPUs (TeraScale, for example ATI Radeon 3000 Graphics). The launcher's OpenGL text drawing does not work on these old drivers.

### Workaround

Run `setx FREYA_RENDERER software` in Command Prompt, fully quit OneClient from the tray, then reopen it.

## Launcher menus lag on Windows on ARM

On Snapdragon X laptops (Adreno GPU) the launcher menus are slow. The default launcher renderer is slow on Adreno.

### Workaround

Run `setx FREYA_RENDERER vulkan` in Command Prompt and restart the launcher.

## Undo

Once a launcher update fixes the issue for your GPU, remove the override and restart the launcher:

```
setx FREYA_RENDERER ""
```

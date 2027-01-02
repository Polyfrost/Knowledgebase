---
description: Fixes for the OneClient launcher window being black, blank, missing text, covered in specks or shrunk to a tiny bar.
---

# Launcher window is black or blank

These problems are in the launcher's own window, not the game. They come from the launcher's OpenGL renderer on some GPUs.

## Black or blank window, or no window at all

The launcher opens, but the window stays black or blank, or no window shows. This mostly happens on Windows with an AMD Radeon integrated GPU (for example Radeon 780M), often on laptops that also have an NVIDIA GPU. It has also been seen on some AMD Radeon RX 6000 desktops. The launcher picks a bad display format on these drivers.

Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out.

### Temporary workaround

Temporary, until the fix ships:

1. Close the launcher fully. Check the system tray, or end it in Task Manager.
2. Press Win+R and run:

   ```
   cmd /c setx FREYA_RENDERER vulkan
   ```
3. Open the launcher again.

If the window is still black, run `cmd /c setx FREYA_RENDERER software` instead and reopen the launcher. Software mode works but the launcher is laggy.

On a laptop with an NVIDIA GPU, you can also force the launcher onto the NVIDIA GPU instead: Windows Settings > System > Display > Graphics, set OneClient to High performance (or use NVIDIA Control Panel).

## Flickering specks or ghost cursors

The launcher shows flickering specks near the Launch button, or speckles and ghost cursors when maximized. Seen on laptops with an Intel UHD GPU plus an NVIDIA GPU.

Known bug, being fixed. Open a support ticket with your launcher log.

## No text in the launcher

Icons and the logo show, but all labels are blank. This happens on old ATI/AMD GPUs (TeraScale, for example ATI Radeon 3000 Graphics). The launcher's OpenGL text drawing does not work on these old drivers.

### Temporary workaround

Temporary, until the fix ships: run `setx FREYA_RENDERER software` in Command Prompt, fully quit OneClient from the tray, then reopen it. Open a support ticket with your launcher log.

## Launcher shrinks to a tiny bar after a monitor is turned off (Windows)

The launcher was minimized, or open on a monitor that is then turned off or unplugged. It shows up on the other screen as a tiny bar about 200 by 35 pixels.

Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out.

## Bottom of the launcher is hidden under the taskbar (Windows)

The window opens larger than the free space on small or scaled screens.

Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out.

## Launcher flickers, or stutters when you change tabs or scroll (Windows)

The flicker happens on Vulkan. The stutter happens on AMD GPUs with OpenGL.

Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out.

## Undo

Once a launcher update fixes the issue for your GPU, remove the override and restart the launcher:

```
setx FREYA_RENDERER ""
```

## The launcher is laggy because OpenGL does not work (Windows)

If the OpenGL driver does not load, the launcher draws on the CPU, which is slow on a large screen. A fix that uses Vulkan in that case is being made.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

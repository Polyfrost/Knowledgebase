---
description: Fix for the OneClient launcher opening as a black or blank window.
---

# Launcher window is black or blank

The OneClient launcher opens, but the window stays black, blank or flickers. This mostly happens on Windows laptops with an AMD Radeon integrated GPU (often paired with an NVIDIA GPU). The launcher's OpenGL renderer picks a bad display format on these drivers.

## Solution

Tell the launcher to use a different renderer.

1. Close the launcher fully (check the system tray).
2. Open Command Prompt and run:

   ```
   setx FREYA_RENDERER vulkan
   ```
3. Open the launcher again.

If the window is still black, run `setx FREYA_RENDERER software` instead and reopen the launcher.

## Undo

Once a launcher update fixes the issue for your GPU, remove the override and restart the launcher:

```
setx FREYA_RENDERER ""
```

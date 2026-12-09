---
description: Visual glitches on 1.21.11 and 26.x with Polydium, ColorSaturation, PolyBlur and mods that work with them.
---

# Graphics glitches (1.21.11 and 26.x)

Many Vulkan glitches come from old GPU drivers. Update the GPU driver first (from NVIDIA, AMD or Intel's site), then update Polydium (OneClient: restart the launcher). If a glitch only happens on Vulkan, switching to OpenGL (**Video Settings > General > Graphics API**) is the quick workaround.

## Corrupted GUI or stray triangles (Intel, Vulkan)

Outdated Intel graphics driver. Update it from Intel's site.

## Random colour flicker (older NVIDIA, Vulkan)

Seen on a GTX 1060 with an old driver. Update the NVIDIA driver.

## Garbled item icons, player preview or menu blur (NVIDIA Pascal, Vulkan)

GUI item icons, the inventory player preview and the menu blur show tile noise. The world looks fine. Seen on a GTX 1050 laptop. Still under investigation.

### Workaround

Switch the Graphics API to OpenGL.

## Striped backgrounds or scrambled terrain (old NVIDIA, Vulkan)

Large textures are garbled on Vulkan but fine on OpenGL. Seen on an MX250 (Pascal) with the legacy 582.x driver. Polydium switches NVIDIA GPUs to Vulkan on its own.

### Workaround

Switch the Graphics API to OpenGL.

## Black flashes (Intel Iris Xe, Vulkan)

Cause not pinned yet.

### Workaround

Switch the Graphics API to OpenGL.

## Vulkan uses the Intel GPU instead of NVIDIA on a laptop

Low FPS and F3 shows the Intel GPU. Polydium's early Vulkan setup hid the NVIDIA GPU on Optimus laptops.

### Workaround

A fix is coming in a Polydium update. Until then, switch the Graphics API to OpenGL, which uses the NVIDIA GPU.

## World freezes after F5 or spectator, black lobby (Intel UHD 620)

Appeared with Polydium 1.4.30.

### Solution

Fixed in Polydium 1.4.33 (OneClient pack v2.0.626 and newer). Update (OneClient: restart the launcher).

## Lobby, title screen or world goes black with ColorSaturation (Intel)

Any non-default saturation uses a texture copy that the Intel OpenGL driver drops, so the screen goes black. A related bug makes F5 show a frozen world.

### Workaround

A fix is coming in the ColorSaturation release after 1.3.4. Until then, set saturation back to default or turn ColorSaturation off.

## PolyBlur blur not drawn (Intel UHD 620)

PolyBlur's texture copy fails on this GPU.

### Solution

Fixed in the PolyBlur release after 2.2.11. Update (OneClient: restart the launcher).

## Black screen or terrain crash with Shade & Saturation Slider (Vulkan)

Shade & Saturation Slider adds something to the terrain shader that Polydium's Vulkan path does not support.

### Workaround

Remove Shade & Saturation Slider, or use OpenGL.

## Shade or saturation slider does nothing (Vulkan)

The terrain saturation setting was not applied on Vulkan.

### Solution

Fixed in Polydium 1.4.28. Update (OneClient: restart the launcher).

## Chunks missing or terrain appears late (occlusion culling)

Chunks that should be visible are hidden (for example while spectating duels), or terrain shows up late behind blocks. A Polydium occlusion culling bug.

### Workaround

A fix is coming in a Polydium release after 1.4.39. Until then, turn Polydium occlusion culling off.

## Versefall sky covers the ground

Polydium draws the sky after terrain, and Versefall's sky effect has no depth test, so it covers the ground and reflections go missing.

### Solution

A fix is coming in the next Polydium update. Versefall also crashes on Vulkan by itself, so use OpenGL with it.

## Distant Horizons terrain moves with the camera

Fixed in Polydium 1.4.16. Update (OneClient: restart the launcher).

## Clouds broken with Better Clouds

Fixed in Polydium 1.4.21. Update (OneClient: restart the launcher).

## Xaero's World Map caches wiped on every load

Fixed in Polydium 1.4.26. Update (OneClient: restart the launcher).

## Polydium toasts show garbled class names

Polydium shows a toast for raw OpenGL calls from mods. When it could not tell which mod made the call, it showed the class name, which is garbled for obfuscated jars.

### Solution

Fixed in Polydium 1.4.27. Toasts now name the mod or jar, and unknown callers share one "An unknown mod" toast.

## Flashback camera or mouse doesn't work (26.2)

An Ixeris clash with Flashback's mouse and camera handling. A fix is coming in an Ixeris update.

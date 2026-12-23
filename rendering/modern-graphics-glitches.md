---
description: Visual glitches on 1.21.11 and 26.x with Polydium, ColorSaturation, PolyBlur and mods that work with them.
---

# Graphics glitches (1.21.11 and 26.x)

Many Vulkan glitches come from old GPU drivers. Update the GPU driver first (from NVIDIA, AMD or Intel's site), then update Polydium (OneClient: restart the launcher).

## Complementary Unbound shaders look white (Vulkan)

Fixed in Polydium 1.4.44. Update (OneClient: restart the launcher).

## World drawn in a small box in the corner with shaders (Vulkan)

Seen with shader packs that scale a pass, such as Foxy. Fixed in Polydium 1.4.44. Update (OneClient: restart the launcher).

## World washed out with Iris shaders (1.21.1)

It looked right only with F3 open or a highlighted inventory slot on screen. Fixed in Polydium 1.4.44. Update (OneClient: restart the launcher).

## Sheep and other mobs all show the same texture variant

Entity Texture Features random and dyed textures (for example Fresh Animations sheep) all showed as one variant. Fixed in Polydium 1.4.44. Update (OneClient: restart the launcher).

## Fog, stars or comets from Atmospherics draw over terrain

Fixed in Polydium 1.4.46. Update (OneClient: restart the launcher).

## Corrupted GUI or stray triangles (Intel, Vulkan)

Outdated Intel graphics driver. Update it from Intel's site.

## Random colour flicker (older NVIDIA, Vulkan)

Seen on a GTX 1060 with an old driver. Update the NVIDIA driver.

## Garbled item icons, player preview or menu blur (NVIDIA Pascal, Vulkan)

GUI item icons, the inventory player preview and the menu blur show tile noise. The world looks fine. Seen on a GTX 1050 laptop. Only happens on Vulkan.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Striped backgrounds or scrambled terrain (old NVIDIA, Vulkan)

Large textures are garbled on Vulkan but fine on OpenGL. Seen on an MX250 (Pascal) with the legacy 582.x driver. Polydium switches NVIDIA GPUs to Vulkan on its own.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Black flashes (Intel Iris Xe, Vulkan)

Cause not pinned yet.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Vulkan uses the Intel GPU instead of NVIDIA on a laptop

Low FPS and F3 shows the Intel GPU. Polydium's early Vulkan setup hid the NVIDIA GPU on Optimus laptops.

Fixed in Polydium 1.4.38. Update (OneClient: restart the launcher).

## World freezes after F5 or spectator, black lobby (Intel UHD 620)

Appeared with Polydium 1.4.30.

### Solution

Fixed in Polydium 1.4.33 (OneClient pack v2.0.626 and newer). Update (OneClient: restart the launcher).

## Lobby, title screen or world goes black with ColorSaturation (Intel)

Any non-default saturation uses a texture copy that the Intel OpenGL driver drops, so the screen goes black. A related bug makes F5 show a frozen world.

Fixed in ColorSaturation 1.3.5. Update (OneClient: restart the launcher).

## PolyBlur blur not drawn (Intel UHD 620)

PolyBlur's texture copy fails on this GPU.

### Solution

Fixed in the PolyBlur release after 2.2.11. Update (OneClient: restart the launcher).

## Black screen or terrain crash with Shade & Saturation Slider (Vulkan)

Shade & Saturation Slider adds something to the terrain shader that Polydium's Vulkan path does not support.

### Workaround

Remove Shade & Saturation Slider.

## Shade or saturation slider does nothing (Vulkan)

The terrain saturation setting was not applied on Vulkan.

### Solution

Fixed in Polydium 1.4.28. Update (OneClient: restart the launcher).

## Chunks missing or terrain appears late (occlusion culling)

Chunks that should be visible are hidden (for example while spectating duels), or terrain shows up late behind blocks. A Polydium occlusion culling bug.

Known bug. Fixed in the next Polydium update. Restart the launcher once it is out.

## Versefall sky covers the ground

Polydium draws the sky after terrain, and Versefall's sky effect has no depth test, so it covers the ground and reflections go missing.

### Solution

A fix is coming in the next Polydium update. Versefall also crashes on Vulkan by itself. That is a known incompatibility being looked at. Open a support ticket with your latest.log so we can track it.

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

### Toast says Gnetum may not render correctly

On Vulkan (1.21.11) Gnetum checks an OpenGL timer that Vulkan does not have. The toast is harmless and the HUD draws normally. Known bug, being fixed.

## Shaderpack shadows missing (Iris, Vulkan)

With Iris shaders on Vulkan, terrain is fully lit and trees and blocks cast no shadows. Seen on AMD with RADV on Linux.

### Solution

Fixed in Polydium 1.4.44. Update (OneClient: restart the launcher).

## Letters missing from menu text (Tekst)

Most lowercase letters are missing from button labels and other menu text, a few letters still show. Caused by Tekst's String Quads.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Flashback camera or mouse doesn't work (26.2, 26.3)

In the replay editor the camera follows the mouse with no button held. An Ixeris clash with Flashback's mouse and camera handling. Fixed in Ixeris 4.7.1. Update (OneClient: restart the launcher).

## Flashback replay editor crashes after tabbing out (26.2, Vulkan)

The game freezes or crashes with `IllegalArgumentException: Scissor size must be >0` when you tab out of the replay editor and back in. A bug in Flashback 0.43.6, the last version for 26.2.

### Solution

26.3 and 26.4 use Flashback 0.50.0 or newer, which has the fix. On 26.2: fixed in Polydium 1.4.47. Update (OneClient: restart the launcher).

## Underwater fog has the wrong colour (26.4)

With Iris installed and no shader pack on, the fog under water shows the sky instead of blue. Iris skips the sky under water and the old sky picture stays. Known bug, being fixed.

## Flashback replay does not open or hangs on the loading screen

`Missing tag` errors in the log. The recording lacks some block or item tags the game needs. Seen on 26.2.

### Solution

Fixed in Polydium 1.5.0. Update (OneClient: restart the launcher).

## Terrain, hand and HUD disappear with Distant Horizons (1.21.1)

Happens with no shader pack on.

Fixed in Polydium 1.4.47. Update (OneClient: restart the launcher).

## Broken geometry with some shader packs (Iris, Vulkan, 1.21.11)

Since Polydium 1.5.0 Iris shader packs run on Vulkan on 1.21.11. Some packs draw the world with broken or stretched geometry there.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Blurry block textures with shader packs (Iris, Vulkan)

With a shader pack on Vulkan and **Texel Interpolation** set to Linear, block textures look blurry.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

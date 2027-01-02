---
description: Visual glitches on 1.21.11 and 26.x with Polydium and mods that work with them.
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

Item icons, the player preview, the menu blur or mobs and players show coloured noise. Seen on GTX 10xx and MX cards. It is an NVIDIA driver bug that only happens on Vulkan.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Striped backgrounds or scrambled terrain (old NVIDIA, Vulkan)

Large textures are garbled on Vulkan but fine on OpenGL. Seen on an MX250 (Pascal) with the legacy 582.x driver. Polydium switches NVIDIA GPUs to Vulkan on its own.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Black flashes (Intel Iris Xe, Vulkan)

Cause not pinned yet.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Chunks missing or terrain appears late (occlusion culling)

Chunks that should be visible are hidden (for example while spectating duels), or terrain shows up late behind blocks. A Polydium occlusion culling bug.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Versefall sky covers the ground

Polydium draws the sky after terrain, and Versefall's sky effect has no depth test, so it covers the ground and reflections go missing. All blocks can look invisible.

### Solution

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

Versefall can also crash the game on Vulkan. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Polydium toast says Gnetum may not render correctly

On Vulkan (1.21.11) Gnetum checked an OpenGL timer that Vulkan does not have. The toast was harmless. Fixed in Gnetum 4.8.0. Update (OneClient: restart the launcher).

## Shaderpack shadows missing (Iris, Vulkan)

With Iris shaders on Vulkan, terrain is fully lit and trees and blocks cast no shadows. Seen on AMD with RADV on Linux.

### Solution

Fixed in Polydium 1.4.44. Update (OneClient: restart the launcher).

## Letters missing from menu text (Tekst)

Most lowercase letters are missing from button labels and other menu text, a few letters still show. Caused by Tekst's String Quads.

On very old Intel graphics (HD 2500, 26.3 with OpenGL), some labels turn into coloured noise while the text next to them is fine. This also comes from Tekst.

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

## Menu drawn twice after changing resource packs (Resource Pack Optimizer)

After a resource reload in game, the OneConfig menu can go blank and tooltips can show under the inventory until you restart.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## A mod's own menu stays blank (1.21.11 to 26.2)

Only the blurred background shows. The log says `Couldn't compile pipeline`, for example `imguimc:pipeline/imgui` with Streamproof's config menu. It happens with menus that use the mod's own shaders.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crystal Glow effects do not show on end crystals

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Name tags with a server's custom font look dark (ImmediatelyFast)

Seen on 1.21.1, 1.21.11 and 26.1.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Armor bar shows on servers that hide it (Detail Armor Bar)

Detail Armor Bar draws its row even when the server's resource pack makes the armor icons empty.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Black screen on 26.3 (AMD, Vulkan)

The game runs, but the picture is black. Seen on an RX 6700 XT with Polydium 1.5.0.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Terrain flashes wrong textures after a pack reload

With **Hide Reload Overlay** on, blocks show the wrong textures for a moment when a resource pack loads in a world, for example a server pack.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Blocks are black or missing, only animated blocks show (Vulkan, 1.21.11)

Blocks such as water, lava, fire and sea lanterns look normal, all others are black. The cause is not known yet.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Rain fog flickers at very low FPS (1.21.11 and newer)

The fog jumps between full and none. This is a Minecraft bug (MC-298558).

Fixed in Polydium 1.5.4. Update (OneClient: restart the launcher).

## No rain in a square right above you

You see it when you look up in the rain. This is a Minecraft bug.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Armor has striped or wrong colours on a server with its own pack (Vulkan)

The colours can change every time you join. Mostly happens with packs that add their own fonts. Seen on an AMD RX 570 on 26.4.1. This is a Minecraft bug that also happens without Polydium.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Lobby holograms do not show (Vulkan, 1.21.11 to 26.2)

The log says `lobby_hologram` failed to compile.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Iris Extra does nothing on Vulkan (1.21.11 to 26.2)

Its shader fixes and options have no effect with a shader pack on Vulkan, because Polydium runs its own copy of Iris there.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Dark box around the held item with iterationT shaders and Punchy

Seen on 26.3 with Vulkan. Punchy draws the held item a second time. Report it to Punchy's developer.

## Held items are cut off close to a wall with shaders (Iris)

Seen on 1.21.11 at a high FOV. With shaders on, Iris draws your hand into the same depth as the world, so a wall right in front of you can cut into it. It does not happen with shaders off. This comes from how Iris works, not from Polydium or the shader pack.

## White box in front of the camera with Skyblocker and shaders (Vulkan, 26.3)

Skyblocker draws its highlight boxes in a way that shader packs break on Vulkan. Skyblocker 6.12.0 still has this bug. A fix for Skyblocker is waiting for review.

## Screenshots are black (old Intel graphics, OpenGL)

F2 screenshots are fully black. Seen on an Intel HD 2500 with 1.21.11 to 26.2.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Water is see-through and lava is dark (old Intel graphics, OpenGL, 26.2)

This is a Minecraft bug (MC-308593) that started in 26.2. Seen on an Intel HD 4000.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Parts of the world are missing in and around portals (Immersive Portals with Sodium)

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Blocks turn flat light blue or white after you dig (OpenGL, 1.21.11)

Whole blocks lose their texture, and F3+A only helps for a short time. This is most likely a bug in Sodium 0.8.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Parts of the screen are cut off in a mod's menu or HUD (OpenGL, 1.21.11 and 26.1)

Fixed in Polydium 1.5.4. Update (OneClient: restart the launcher).

## WikiRenderer pictures show mob shadows outside the area

Fixed in Polydium 1.5.4. Update (OneClient: restart the launcher).

## No Mojang logo while resource packs reload

This is on purpose. Polydium's **Hide Reload Overlay** is on by default and hides the full loading screen. To get the logo back, turn it off in OneConfig > Polydium.

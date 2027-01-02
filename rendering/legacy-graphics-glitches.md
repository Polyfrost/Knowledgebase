---
description: 1.8.9 visual glitches with Argentum, Polydium, PolyBlur and other rendering mods.
---

# 1.8.9 graphics glitches

Update first. In OneClient, restart the launcher so the pack picks up the latest Argentum and Polydium.

## Black or flickering background behind inventory and pause menu (NVIDIA laptops)

Seen on NVIDIA Optimus laptops. NVIDIA "Threaded optimization" breaks some of the draws Argentum uses. Argentum turns it off on its own for NVIDIA, but missed Optimus laptops.

Fixed in Argentum 1.3.3. Update (OneClient: restart the launcher).

## Inventory and GUI backgrounds fully black with blur mods

Legacy GUI Blur conflicts with PolyBlur.

### Workaround

Remove Legacy GUI Blur and restart the game. If it is still black (seen on an NVIDIA Quadro), open a support ticket with your latest.log so we can track it.

## Every menu is a flat dark screen, or the screen turns flat light blue (AMD)

Seen on AMD Radeon GPUs: every menu is flat dark (iGPU), or the whole window turns flat sky colour or light blue with no terrain or HUD when joining a server (older AMD GPUs and drivers). An Argentum framebuffer bug on AMD drivers.

Fixed in Argentum 1.2.0. Update (OneClient: restart the launcher).

## Player skin garbled in the inventory preview, or burning players invisible

The inventory player preview shows a wrong texture (atlas, glyph noise, white head), or players on fire have no body. It happens at random and lasts for the session. An Argentum 1.1.2 bug.

Fixed in Argentum 1.2.0. Update (OneClient: restart the launcher).

## Leather or dyed armour shows grey or white

On 1.8.9, coloured leather armour draws grey or white, like iron or white wool. An Argentum 1.1.2 bug.

Fixed in Argentum 1.2.0. Update (OneClient: restart the launcher).

## Blocks invisible or white (old Intel GPU)

`sodium:blocks` shader fails to compile, `GL_EXT_gpu_shader4` not supported.

The terrain shader needs an OpenGL feature that old Intel drivers do not have.

### Workaround

A fix is coming in an Argentum update. Until then, ask staff for a patched build.

## Smeared or stale screen after closing a shop or dying (Mint mod)

The Mint (Bedwars) mod leaves the render state out of sync when it draws waypoint icons. Seen in first person with Argentum direct rendering off.

Known incompatibility, being looked at. Open a support ticket with your latest.log so we can track it.

## Team-coloured outlines show white (LegacyEntityGlow)

Argentum 1.1.1 and newer entity instancing ignores how LegacyEntityGlow sets the team colour.

Known bug. Fixed in the next Argentum update. Restart the launcher once it is out.

## 3D skin layers look flat (LegacySkinLayers)

Argentum entity instancing skips the code that draws 3D layers, and Sarcio's `mem.leak.uploaded_texture_image` option clears the skin image LegacySkinLayers reads.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Hard line between sky and void with shaders, custom sky cut at the horizon

Argentum's lower sky plane turned dark with shader packs like BSL and Complementary, and covered custom sky layers.

### Solution

Cera 1.3.1 fixes the dark plane. The hard edge where a custom sky stops at the horizon is still there with shaders. Known bug, being fixed. On older builds, make sure **Video > Environment > Lower Sky** is on.

## Complementary Shaders white or too bright

`unexpected '}'` shader compile errors. The shader loader misread some shader lines, which broke entities, hand, terrain and blocks.

Known bug. Fixed in the next Argentum update. Restart the launcher once it is out.

## F3 text flickers or vanishes with the pause menu open

A Polydium 1.8.9 bug. A fix is coming in the next Polydium 1.8.9 release. Update (OneClient: restart the launcher).

## One-frame flash with missing terrain when pressing F5

Occlusion culling used the previous frame after a perspective change. A fix is coming in an Argentum update.

## Hitch at sunrise and sunset

An Argentum sky colour bug. A fix is coming in an Argentum update.

## Sky and fog flash black as you move (Zelkam pack)

The sky and fog keep switching between their normal colour and black when you walk or jump, usually around y=68–73. Seen with the Zelkam pack, but any pack with custom sky colours can do it.

The pack's sky and fog colour images (`sky0.png` and `fog0.png`) have black areas in them. Cera reads one pixel from each, and which pixel depends on your height and biome, so moving can land you on a black one. OptiFine blends nearby pixels together, which is why the pack looks fine there.

### Solution

This is a problem with the pack and won't be fixed in Cera. Remove the broken images from the pack: unzip it in your `resourcepacks` folder, then delete `sky0.png` and `fog0.png` from `assets/minecraft/mcpatcher/colormap/`.

## Broken blocks leave a black spot briefly

Legacy Starlight computes light a tick late, so Argentum rebuilds the chunk with no light. A fix is coming in a Legacy Starlight update.

## Wrapped chat line loses its first part (Chatting)

With the Poppins chat font in Chatting 3.2.7 and Argentum, wrapped chat drops the first chunk, and copying the message is broken too. Without Argentum the wrap works.

### Solution

A fix is coming in the Chatting release after 3.2.8. Update when it is out.

## Black dots on snow and other bright blocks with Complementary (1.8.9)

Dark speckles in corners and creases with the shader pack's anti-aliasing (FXAA) on. The shader loader in Argentum and Cera 1.3.0 and 1.3.1 reads an outdated image.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Wispy shaders do not compile (1.8.9)

Errors about `uint` or `mediump`. Seen with Wispy 1.4.6 on Intel graphics. The pack uses words that strict drivers do not accept in old shaders, and Cera does not translate them.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Enchant glint on potions looks weaker than vanilla

Argentum draws one glint for the whole item icon, vanilla draws one per layer. It also affects leather armor and spawn eggs.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Hitbox lines hidden behind the mob (F3+B)

Argentum draws the hitbox before the mob, so lines in front of the model are covered.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## No terrain with Rescale (1.8.9)

The world draws no terrain when Rescale is installed. Rescale sets the camera projection itself, which Polydium and ForgeCompat did not expect.

Polydium-Legacy 1.4.47 has Polydium's part of the fix. The rest is fixed in ForgeCompat 1.1.12. Update (OneClient: restart the launcher).

## Colours look oversaturated after changing resource packs (1.8.9)

Any resource pack makes colours look oversaturated until you press F5. The vanilla "Super Secret Settings" shader comes back on every pack reload.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Inventory shows your player from behind (1.8.9)

The bundled Legacy GUI Blur leaves a render setting off after it blurs the screen. It shows only sometimes, mostly with Fast graphics.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Jacket under the chin disappears with 3D skin layers (1.8.9)

Argentum draws the 3D skin layers in the wrong order, so the hat layer can hide the jacket.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## See-through holes in stained glass while you break it (1.8.9)

The cracks show what is behind the glass, without its colour. This is a Minecraft 1.8.9 bug.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## See-through hole for one frame when you place or break a block (1.8.9)

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The loading screen logo is blurry and too big (Vulkan, 1.8.9)

It happens on high-DPI screens with Polydium 1.5.0.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Block outlines are thin with a shader pack (macOS, Vulkan, 1.8.9)

The outline is always 1 pixel wide while a shader pack is on.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Terrain or mobs are missing after joining until you move the camera (1.8.9)

It mostly happens on slow or busy PCs. Fixed in Argentum 1.3.3. Update (OneClient: restart the launcher).

## Bodies of players, mobs and dropped items are missing (1.8.9)

Name tags still show, and a cape can float in the air. Essential's cape code conflicts with Argentum when a player with a cape is in view. Some Forge mods, such as NametagEdit 0.1, load Essential on their own, so you can have it without installing it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Selecting text in chat covers it with a blue box (macOS, Vulkan, 1.8.9)

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Fixed in Argentum 1.3.3

Update (OneClient: restart the launcher).

* **Dropped and held items miss their enchantment glint.**
* **Blocks moved by pistons flash when they stop.**
* **The red damage colour is missing on wolf heads and tails, and looks wrong on the ender dragon.**
* **Mobs and name tags in menus flash purple after an enchanted item was drawn.**
* **Wings and similar models from other mods flicker.**
* **Your hand shows in spectator mode with shaders.**

## The whole game is black on Vulkan (AMD, Windows, 1.8.9)

`No swapchain for this frame: Vulkan could not read the surface size: error -13` repeats in the log. Seen on a Radeon RX 550.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Bold text looks too thick with an HD font pack (1.8.9)

Argentum draws bold text with the same offset for every font size, so it looks heavier than in OptiFine.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Players and mobs look see-through or too bright (1.8.9)

They look like holograms, often only from some angles. Argentum can draw them with the wrong blending when no entity on screen has a glowing outline.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The whole screen flickers with a shader pack and Only Send Changes (1.8.9)

**Only Send Changes** is a new Polydium 1.6.0 option and is off by default.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Leaves flicker see-through at a low render distance (1.8.9)

It happens below 4 chunks of render distance with Fast leaves, when a HUD shows an enchanted or glowing item, such as a nether star in the hotbar.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The world flashes black with one resource pack, but the HUD stays (1.8.9)

It can happen when the pack has a fully transparent vignette texture and a glowing entity is on screen.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Block cracks have no light outline with Smooth Lighting off (1.8.9)

Vanilla 1.8.9 does this too. The light pixels next to the cracks fade on the sides of a block.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A thin ledge between a player's legs and body (1.8.9)

Vanilla 1.8.9 draws standing legs slightly behind the body. Newer versions do not.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Miniature Shader does not work on Vulkan (1.8.9)

Most of the pack fails to compile, so blocks and water look like they do without shaders. The pack has its own `round` function, which clashes with a built-in one.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Armor on baby zombies is too dark (1.8.9)

It happens when the baby zombie holds an item. Armor on wither skeletons is too bright for the same reason. Argentum lights these differently than vanilla.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

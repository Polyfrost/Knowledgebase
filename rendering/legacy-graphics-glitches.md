---
description: 1.8.9 visual glitches with Argentum, Polydium, PolyBlur and other rendering mods.
---

# 1.8.9 graphics glitches

Update first. In OneClient, restart the launcher so the pack picks up the latest Argentum and Polydium. If a glitch only appears with Argentum, disabling Argentum confirms it.

## Lobby shows no terrain, or is empty

The PolyPlus lobby shows only players, the tree and presents, or nothing. Argentum 1.1.0 and 1.1.1 broke the lobby terrain shader.

### Solution

Fixed in Argentum 1.1.2. Update (OneClient: restart the launcher).

## Black or flickering background behind inventory and pause menu (NVIDIA laptops)

Seen on NVIDIA Optimus laptops. NVIDIA "Threaded optimization" breaks some of the draws Argentum uses. Argentum turns it off on its own for NVIDIA, but missed Optimus laptops.

### Workaround

NVIDIA Control Panel > **Manage 3D settings > Program settings > javaw.exe**, set **Threaded optimization** to **Off**. A fix is coming in an Argentum update.

## Inventory and GUI backgrounds fully black with blur mods

Legacy GUI Blur conflicts with PolyBlur.

### Workaround

Remove Legacy GUI Blur and restart the game. If it is still black (seen on an NVIDIA Quadro), remove PolyBlur too, or set NVIDIA **Threaded optimization** to **Off** as above.

## Every menu is a flat dark screen, or the screen turns flat light blue (AMD)

Seen on AMD Radeon GPUs: every menu is flat dark (iGPU), or the screen turns light blue when joining a server (RX 580 with an older driver). An Argentum framebuffer bug on AMD drivers.

### Workaround

Disable Argentum until the next Argentum release, which fixes it.

## Player skin garbled in the inventory preview, or burning players invisible

The inventory player preview shows a wrong texture (atlas, glyph noise, white head), or players on fire have no body. It happens at random and lasts for the session. An Argentum 1.1.2 bug.

### Workaround

A fix is coming in the Argentum release after 1.1.2. Until then, disable Argentum.

## Leather or dyed armour shows grey or white

On 1.8.9, coloured leather armour draws grey or white, like iron or white wool. An Argentum 1.1.2 bug.

### Workaround

A fix is coming in the Argentum release after 1.1.2. Until then, disable Argentum.

## Blocks invisible or white (old Intel GPU)

`sodium:blocks` shader fails to compile, `GL_EXT_gpu_shader4` not supported.

The terrain shader needs an OpenGL feature that old Intel drivers do not have.

### Workaround

A fix is coming in an Argentum update. Until then, ask staff for a patched build.

## Smeared or stale screen after closing a shop or dying (Mint mod)

The Mint (Bedwars) mod leaves the render state out of sync when it draws waypoint icons. Seen in first person with Argentum direct rendering off.

### Workaround

Disable the Mint mod until a compatible Argentum update ships.

## Team-coloured outlines show white (LegacyEntityGlow)

Argentum 1.1.1 and newer entity instancing ignores how LegacyEntityGlow sets the team colour.

### Workaround

A fix is coming in an Argentum update. Until then, turn off **Argentum > Entity Instancing**.

## 3D skin layers look flat (LegacySkinLayers)

Argentum entity instancing skips the code that draws 3D layers, and Sarcio's `mem.leak.uploaded_texture_image` option clears the skin image LegacySkinLayers reads.

### Workaround

Turn off Argentum entity instancing and Sarcio `mem.leak.uploaded_texture_image`.

## Hard line between sky and void with shaders, custom sky cut at the horizon

Argentum's lower sky plane turned dark with shader packs like BSL and Complementary, and covered custom sky layers.

### Solution

A fix is coming in the next Argentum release. On older builds, make sure **Video > Environment > Lower Sky** is on.

## Complementary Shaders white or too bright

`unexpected '}'` shader compile errors. The shader loader misread some shader lines, which broke entities, hand, terrain and blocks.

### Workaround

A fix is coming in an Argentum update. Until then, use another shader pack, such as BSL.

## F3 text flickers or vanishes with the pause menu open

A Polydium 1.8.9 bug. Polydium 1.4.30 fixed one F3 flicker. A fix for the remaining F3 and pause menu flicker is coming in the next Polydium 1.8.9 release. Update (OneClient: restart the launcher).

## One-frame flash with missing terrain when pressing F5

Occlusion culling used the previous frame after a perspective change. A fix is coming in an Argentum update.

## Hitch at sunrise and sunset

An Argentum sky colour bug. A fix is coming in an Argentum update.

## Broken blocks leave a black spot briefly

Legacy Starlight computes light a tick late, so Argentum rebuilds the chunk with no light. A fix is coming in a Legacy Starlight update.

## Fishing rod bobber and line appear late

Sarcio's "delay close projectiles" render fix also hides the fishing bobber for its first 2 ticks.

### Workaround

Turn off the delay close projectiles render fix in the Sarcio settings until a fixed Sarcio ships.

## Wrapped chat line loses its first part (Chatting)

With the Poppins chat font in Chatting 3.2.7 and Argentum, wrapped chat drops the first chunk, and copying the message is broken too. Without Argentum the wrap works.

### Solution

A fix is coming in the Chatting release after 3.2.8. Update when it is out.

## Ping menu missing with Direct Rendering

### Solution

Update to PolyCompose 3.1.0 and Argentum 1.1.0, turn Direct Rendering back on and restart.

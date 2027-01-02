---
description: Resource pack load failures, slow reloads, GPU out of memory errors and lost sound with Polydium.
---

# Resource packs and GPU memory (1.21.11 and 26.x)

Problems loading resource packs, mostly big server packs, on modern versions with Polydium. Update Polydium first (OneClient: restart the launcher).

## Pack turns itself off on 1.21.11 Vulkan: `'main' function already has a body`

`'main' function already has a body` and `'polydium_glMain' no matching overloaded function`, for example in `rendertype_clouds`. The game then turns off all packs. Seen with the Faithless 1.21.11 pack.

Polydium's Vulkan path mishandles pack shaders that contain more than one `main` function, such as one in a comment or a disabled branch.

### Solution

Fixed in Polydium 1.5.0. Update (OneClient: restart the launcher).

## CubeCraft's pack does not load on Vulkan

`'gl_FragDepth' : identifiers starting with gl_ are reserved` in the log, then the game turns off all packs. Seen on 26.2.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Your player is stretched to a corner in the inventory (CubeCraft)

Parts of the player preview, such as a leg or the elytra, stretch to the top left while you move. This is a bug in CubeCraft's server pack, not in OneClient. It also happens without Polydium.

It can go on after you leave the server if you used Keyframe, because of [a Keyframe bug](../mods/keyframe.md#a-servers-resource-pack-stays-on-after-closing-a-replay).

## Pack turns itself off: `Could not find any texture` for `packed_packs.folderpack`

`Could not find any texture .png for slot 'default' of minecraft:packed_packs.folderpack`. Packed Packs leaves `packed_packs.folderpack.json` files inside a pack, and Polytone then reads them as its own files. A reload can then turn off every pack.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Hoplite's pack does not load, or items are black (Vulkan, 1.21.11 and 26.1)

Hoplite requires its pack, so you get disconnected when it fails to load. Items and other models can also turn black or look wrong with other packs that replace the item shaders.

Fixed in Polydium 1.5.4. Update (OneClient: restart the launcher).

On 26.2 with a Snapdragon PC (Adreno GPU), the pack can still fail on Vulkan and Hoplite kicks you. The log shows `VK_ERROR_UNKNOWN` for `minecraft:pipeline/gui_text`. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Server HUD, minimap or icons missing or misplaced (26.3 and newer)

Some servers draw their HUD with shaders in their resource pack, for example Ravengard. On Wynncraft, menus such as the character select are in the wrong place. Polydium replaces pack shaders it takes for outdated ones with the vanilla ones. The log then says `has a pre-26.3 shader` and `using the one from vanilla instead`.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Server pack takes very long to load on join

Packs with many custom items make vanilla model baking very slow, worst on low-end PCs. A Polydium fix brought one join down to about 8 seconds. It ships in an upcoming Polydium release. Update when it is out.

## No loading screen during a pack reload, game looks frozen

Polydium hides the reload screen and keeps drawing the game, with no sign of progress. On a slow PC a long reload looks like a freeze. Wait for it to finish. Since Polydium 1.5.1 a progress bar shows. Update (OneClient: restart the launcher).

## Crash: "Could not load image: Out of memory"

`Could not load image: Out of memory`

Polydium texture upscaling makes atlases bigger, and 4 GB of RAM is too little with a big server pack.

### Workaround

Temporary, until the fix ships: raise allocated RAM to 6 GB in the launcher. Open a support ticket with your latest.log so we can track it.

## Sky pack runs out of video memory (Nuit + Hyper Realistic Sky)

`VK_ERROR_OUT_OF_DEVICE_MEMORY`, then `VK_ERROR_DEVICE_LOST`. The sky mod uploads every skybox texture at reload.

### Workaround

A fix is coming in a Polydium update. Until then, use a lighter sky pack.

## No sound after changing resource packs

All sound is gone after a resource pack reload. The **Record-able** mod shuts its audio down on reload and never restarts it. Known incompatibility, being looked at. Open a support ticket with your latest.log so we can track it.

## Sounds slowly cut out while playing, until nothing plays

A resource pack has a broken sound file, for example a hurt sound. Every time the game fails to play it, one sound slot stays taken. Once all slots are taken, new sounds stop.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Do packs moved in Packed Packs stay in the folder?

Yes. Moving a pack between lists in the Packed Packs screen only changes which list it is in. The files stay in your `resourcepacks` folder.

## VRAM fills up on servers with big custom fonts

Servers whose resource pack has many large font textures can push VRAM over budget, which causes GPU spikes when chunks load. ImmediatelyFast keeps a large texture for every font page.

On 1.21.11 to 26.2, ImmediatelyFast also rebuilds all fonts of a server's pack at full size when you leave that server or close a replay of it. If the GPU runs out of memory then, the game turns off your own resource packs. Turn them back on in the Resource Packs screen.

Server packs with hundreds of fonts also use a lot of normal RAM. One pack took about 800 MB, which makes a PC with 8 GB freeze for seconds.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Text or player names are invisible with an old resource pack

The pack has core shaders made for an older Minecraft version, for example an old `rendertype_text_see_through`. They load without an error but draw nothing. Seen on 1.21.11, 26.1 and 26.2.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## All packs turn off: `Could not resolve explicit texture` (Polytone)

`Could not resolve explicit texture at location ...`, then `Caught error loading resourcepacks, removing all selected resourcepacks`. One pack has a colormap that points to a texture it does not contain, for example an OptiFine `.properties` file without its image. A reload in a world then turns off every pack. Seen on 1.21.11.

### Solution

Remove the pack that names the missing texture in the log, then turn the others back on. A Polydium fix that keeps the other packs on is being worked on.

## Packs with Polytone sky shaders turn off or look wrong (Vulkan)

On 26.2, packs such as Sunbathing Godrays are removed while loading, with `Unable to find shader defined uniform (CloudsEnabled)` in the log. On 1.21.11 and 26.1, the pack's shader can show wrong colours, or the game crashes with `Missing uniform`.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash or packs turn off when you enable resource packs (Vulkan, integrated graphics)

`Failed to create image`, `Failed to allocate VkBuffer` or `VK_ERROR_OUT_OF_DEVICE_MEMORY`. Loading big packs needs more graphics memory for a moment than the integrated GPU has. Seen on AMD Ryzen graphics on 26.2 and 26.4.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

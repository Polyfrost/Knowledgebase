---
description: Resource pack load failures, slow reloads, GPU out of memory errors and lost sound with Polydium.
---

# Resource packs and GPU memory (1.21.11 and 26.x)

Problems loading resource packs, mostly big server packs, on modern versions with Polydium. Update Polydium first (OneClient: restart the launcher).

## "Resource reload failed" and all packs get dropped (26.3)

`Resource reload failed`

The server or local pack ships old core shaders (for example an old enchant glint or text shader) that 26.3 rejects.

### Solution

Fixed in Polydium 1.4.24. It falls back for old core shaders. Update (OneClient: restart the launcher).

## Server pack shaders fail to compile on Vulkan

A shader compile error, for example in `core/rendertype_text.vsh`. Polydium's Vulkan path did not handle line continuations in pack shaders.

### Solution

Fixed in Polydium 1.4.26. Update (OneClient: restart the launcher).

## Freeze or long load when a server pack applies

Fixed in Polydium 1.4.26. Update (OneClient: restart the launcher).

## Server pack takes very long to load on join

Packs with many custom items make vanilla model baking very slow, worst on low-end PCs. A Polydium fix brought one join down to about 8 seconds. It ships in an upcoming Polydium release. Update when it is out.

## Pack reload stuck, or world looks live but you can't move

After a resource pack reload, the game seems stuck or blocks input. A hidden reload screen was still blocking input.

### Solution

Fixed in Polydium 1.4.38. Update (OneClient: restart the launcher).

## Packs get unequipped on reload: `VK_ERROR_OUT_OF_DEVICE_MEMORY`

`VK_ERROR_OUT_OF_DEVICE_MEMORY: Failed to create image`, then "Caught error loading resourcepacks", "Resource pack could not be loaded" or "Texture view does not exist".

Big pack textures fill the small video memory of integrated GPUs (mostly AMD Ryzen APUs) on Vulkan. Very large server packs (8192 atlases) can hit AMD's Vulkan limits.

### Solution

Fixed in Polydium 1.4.30. Update (OneClient: restart the launcher).

### Workaround

If it still happens with a very large server pack, switch the Graphics API to OpenGL for that server, or raise allocated RAM to about 6 GB.

## Crash: "Could not load image: Out of memory"

`Could not load image: Out of memory`

Polydium texture upscaling makes atlases bigger, and 4 GB of RAM is too little with a big server pack.

### Workaround

Raise allocated RAM to 6 GB in the launcher.

## Sky pack runs out of video memory (Nuit + Hyper Realistic Sky)

`VK_ERROR_OUT_OF_DEVICE_MEMORY`, then `VK_ERROR_DEVICE_LOST`. The sky mod uploads every skybox texture at reload.

### Workaround

A fix is coming in a Polydium update. Until then, use a lighter sky pack.

## No sound after changing resource packs

All sound is gone after a resource pack reload.

### Solution

Fixed in Polydium 1.4.28. Update (OneClient: restart the launcher).

If you use the **Record-able** mod and still lose sound, Record-able shuts its audio down on reload and never restarts it. Remove Record-able, or add this JVM argument:

```
-Dpolydium.disable=AudioDeviceReuse
```

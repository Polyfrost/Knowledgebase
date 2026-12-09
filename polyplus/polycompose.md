---
description: Bugs in PolyCompose, the UI library behind OneConfig and PolyPlus menus, and the versions that fix them.
---

# PolyCompose issues

PolyCompose draws the OneConfig and PolyPlus menus. OneClient ships it in its bundles. Restart the OneClient launcher to get the newest version.

## Crash: VerifyError

Error: `java.lang.VerifyError` from PolyCompose.

### Solution

Fixed in PolyCompose 3.1.3. Update (OneClient: restart the launcher).

## Crash with VulkanMod: `VerifyError` "Bad local variable type"

Error: `java.lang.VerifyError: Bad local variable type ... modifyExpressionValue$...$polycompose$fadeItem(I)I`

VulkanMod 0.6.8 replaces a vanilla method that PolyCompose also changes. Seen on 1.21.11.

### Workaround

A PolyCompose fix is in progress. Until then, do one of these:

* Use Polydium's Vulkan backend instead of VulkanMod.
* Remove OneConfig and PolyCompose while using VulkanMod.

## Menu blur broken after switching to Vulkan, or blur fade slider does nothing

PolyCompose blur did not handle the Vulkan backend, and the blur fade slider did not react to clicks.

### Solution

Fixed in PolyCompose 3.1.1. Update (OneClient: restart the launcher).

## Three-dot menu flickers or does not open

PolyCompose 3.1.0 and older raised the game window when a menu took focus. In exclusive fullscreen on Windows this flickers the screen and drops the popup.

### Solution

Fixed in PolyCompose 3.1.1. Update (OneClient: restart the launcher).

## "PolyCompose profiler" overlay opens when changing the volume

Some keyboards send media and volume keys as keys the game does not know. An unbound profiler keybind matched them inside OneConfig and OneClient screens.

### Solution

Fixed in the PolyCompose release after 3.1.2. Update (OneClient: restart the launcher). On older versions, rebind the PolyCompose profiler key.

## Own Social DM messages show as solid blue boxes with no text

On small windows (smaller than 1600x900 at 100% scale, for example 1366x768) the message bubble border filled the whole message. Seen on 26.3.

### Solution

Fixed in the PolyCompose release after 3.1.2. Update once it is out.

## Chroma HUD colour only changes when the HUD text changes (1.8.9)

PolyCompose recoloured cached text, but the new colours never reached the GPU.

### Solution

Fixed in the PolyCompose release after 3.1.2. Update (OneClient: restart the launcher). Chroma on a white base colour always stays white.

## Images inside rounded panels do not show

PolyCompose 3.0.7 and older drew images inside rounded panels as nothing.

### Solution

Fixed in PolyCompose 3.0.8. Update (OneClient: restart the launcher).

## Low FPS on macOS with the EvergreenHUD Inventory HUD on

Since PolyCompose 3.1.2 the Inventory HUD draws every slot separately. That is about 15 extra draw calls per frame, and each one costs a lot on Apple GPUs. Seen on 26.3.

### Workaround

Turn off the EvergreenHUD Inventory HUD. A fix is in progress. To compare FPS with the HUD on and off, launch with `-Dpolydium.gpuProfiler=true` and run `/polydium gpuprofile 10`.

## Glass panels with the Minecraft font

Not possible in current releases. The Minecraft font is part of the "Minecraft" UI style, which also turns off glass and uses square, solid panels.

A Font option for custom themes is coming. Then you can make a custom theme from PolyGlass or PolyFrosted and set Font to Minecraft.

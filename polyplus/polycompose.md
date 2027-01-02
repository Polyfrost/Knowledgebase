---
description: Bugs in PolyCompose, the UI library behind OneConfig and PolyPlus menus, and the versions that fix them.
---

# PolyCompose issues

PolyCompose draws the OneConfig and PolyPlus menus. OneClient ships it in its bundles. Restart the OneClient launcher to get the newest version.

## Crash with VulkanMod: `VerifyError` "Bad local variable type"

Error: `java.lang.VerifyError: Bad local variable type ... modifyExpressionValue$...$polycompose$fadeItem(I)I`

VulkanMod 0.6.8 replaces a vanilla method that PolyCompose also changes. Seen on 1.21.11.

### Solution

Remove VulkanMod. Polydium has its own Vulkan backend (Minecraft 1.8.9, and 1.21.11 and newer).

## Chroma HUD colour only changes when the HUD text changes (1.8.9)

PolyCompose recoloured cached text, but the new colours never reached the GPU.

### Solution

Fixed in PolyCompose 3.1.7. Update (OneClient: restart the launcher). Chroma on a white base colour always stays white.

## Low FPS on macOS with the EvergreenHUD Inventory HUD on

Since PolyCompose 3.1.2 the Inventory HUD draws every slot separately. That is about 15 extra draw calls per frame, and each one costs a lot on Apple GPUs. Seen on 26.3.

### Solution

Known bug, being fixed. Open a support ticket with your `latest.log` and a spark profile so we can track it.

## Menu blur is missing with Blur+

Fixed in PolyCompose 3.3.0. Update (OneClient: restart the launcher).

## A profiler overlay opens when you press F9

Older versions put PolyCompose's profiler overlay on F9, which is also Keyframe's record key.

Fixed in PolyCompose 3.3.0. Update (OneClient: restart the launcher). The overlay key is now unbound. If you use the overlay, bind **Toggle profiler overlay** in Controls again.

## Controller buttons show while playing with keyboard and mouse

Known bug. Fixed in the next PolyCompose update. Restart the launcher once it is out.

## Fixed in the next PolyCompose update

Restart the launcher once it is out.

* **The crash screen or another screen is blank, or does not open, while the game starts.**
* **Text keeps its old size after a font or resource pack change.**
* **Player and entity previews stay blank at very low FPS.**
* **Crash while loading a player head.**
* **Wrong item icons (1.8.9 and 1.21.1).**
* **Some letters are a pixel too wide in centered text with the game's font.**
* **Gray images are too bright (1.21.1 and older).**
* **A popup closes by itself while you type in a search box above a list.**

## A screen closes by itself after the game was minimized

A screen that opens while the game is minimized, such as the Keyframe editor, can fail and close.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A player head keeps the default skin until you restart

After several failed downloads, PolyCompose stops trying to load the skin.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash: `Cannot wait on a fence for the current submit`

Seen on 26.3 with OpenGL and a mod that adds chroma text. It can happen on 26.2 and newer when you open the OneConfig menu.

The bug is in the mod that adds the chroma text: it moves to its next buffer several times per frame instead of once. Update that mod. If it has no fix yet, remove it and report the crash to its developer.

## Mod cards or menus flash with blue, yellow or red boxes

This is most likely PolyCompose's debug option **Flash redrawn areas**. It marks the parts of a menu that were just drawn again. It is off by default, but stays on after a restart once you turn it on.

Run `/polycompose profiler off`. If the boxes still show, open a support ticket with your latest.log and a screenshot.

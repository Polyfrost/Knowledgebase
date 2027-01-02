---
description: OverflowAnimations settings and known issues.
---

# OverflowAnimations

## Armor turns red when hit

**Armor When Hit** defaults to Red (1.7 style). Set it to **Unchanged**.

## Where is the 1.7 hit color setting?

OverflowAnimations > Other > **Hit Color Style**.

## Where are the "viewmodel" settings?

The options do not use the word "viewmodel", so search finds nothing. From the next OverflowAnimations update, searching for it works. Open OverflowAnimations > **Custom Item Size and Position**: Item Offset, Rotation and Scale X/Y/Z, Scale Hand With Item, First Person Item Positions.

## Screen shake and swing style on 1.21+

Set the hurt shake setting to the version you want (1.8 for the old style). **Swing When Swapping Items** restores the swap swing on 26.3.

## Disable the item swing rotation

The next OverflowAnimations update adds a **Disable Swing Rotation** option. Restart the launcher once it is out.

## Swapped-to item plays the spear's stab swing (26.3)

Vanilla 26.3 locks the swing animation when the swing starts.

### Solution

Enable OverflowAnimations and keep Items > **Swing When Swapping Items** on **26.2** (the default). The swapped item then uses its own animation.

## 1.9 equip animation differs between the 1.7 and Modern presets

This is intended. The 1.7 equip animation does not re-equip when the stack count changes (for example a server refilling 63 to 64). Vanilla and Modern do. Change the item switch / equip animation setting if you want the other behaviour.

## Camera snaps or feels stuck mid-air when hit in PvP (1.8.9)

**[1.7] Offset Hurt Tilt Time** (on by default with the legacy preset) shifts the hurt tilt a tick early. The camera rolls on hit before the player moves.

### Solution

Known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.

## Hand swings when clicking items in server GUI menus (1.8.9)

**Drop Item Swing** plays a swing when a menu closes with an item on the cursor. Servers do this when they swap menus (for example party menus).

### Solution

Known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.

## Hand "pops" when swapping elytra or armor

Caused by OverflowAnimations' equip animation.

### Solution

Known bug. The instant armor swap fix ships in the next OverflowAnimations update. Restart the launcher once it is out.

## Fishing Rod Position does nothing (1.8.9)

The 1.13 and 1.17+ options only moved the line, not the held rod. The 1.7 option was skipped with the Lunar-style item positions option on, or with a 3D rod model from a resource pack.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Potions keep the old colour after turning off Colored Potion Bottles (1.8.9)

Argentum keeps the already drawn item icons. Press F3+T to refresh them.

Known bug, being fixed. Open a support ticket with your latest.log.

## Shield only shows raised for a moment while blocking (1.21.11 and older)

With the 1.7 or 1.8 Equip Animation, holding right click with a shield shows it lowered most of the time, with only short raised frames.

Known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.

## Enchant glint missing on armor or held items

With OverflowAnimations 5.1.15, the glint is missing on some worn armor, and on held or dropped items in third person and on other players.

* **Worn armor on 26.3:** known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.
* **Held or dropped items:** known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Hotbar icons show the background through enchanted items

With item glint set to 1.7 style, enchanted items in the VanillaHUD hotbar let the background show through the icon.

Known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.

## No arrow on the bow while drawing it (1.21.11 to 26.2)

Happens in first person with the 1.7 or 1.8 Equip Animation.

Known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.

## "Equip Animation When Using Items" does nothing

Happens with the 1.7 or 1.8 Equip Animation.

Known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.

## Server armor textures look wrong while a player is hurt

The hurt tint replaced the special armor shaders some server packs use.

Known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.

## 2D dropped items vanish for half of every spin

Known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.

## Stripes on hurt mobs with the 1.7 hit color (1.8.9)

Known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.

## Strikethrough text is too high with ViaFabricPlus

The line moves up twice on 1.12.2 and older servers, and the option to turn the fix off is missing.

Known bug. Fixed in the next OverflowAnimations update. Restart the launcher once it is out.

## Two settings do the opposite of their name (1.21.11 and newer)

**Show Projectiles Right Away** and **Don't Move Cape With a Chestplate** are reversed.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Old clouds are invisible with Improved Transparency (26.3)

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## 2D dropped items do not face the camera

In OverflowAnimations 5.1.15 this is a separate option. Turn on **Dropped Items Face the Camera** under Items and Combat. From the next update, 2D items always face the camera.

## Dropped items in one spot flicker with stripes

It happens when different flat items lie on the same spot and face the camera, for example at a Bed Wars generator.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Thick fog in dark caves at normal heights (1.21.11 and newer)

You only see a few blocks far above the bottom of the world in survival, but creative is clear. It happens when **[1.7] Void Fog and Particles** is set to Both or Fog Only, because the fog is still measured from Y 0.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

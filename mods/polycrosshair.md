---
description: PolyCrosshair settings and known issues.
---

# PolyCrosshair

## The crosshair is tiny

**Use Custom Scale** is on with Scale 1. It can be on in General, Normal, Friendly, Enemy, Elytra or Customize Vanilla Crosshair. The scale is divided by GUI scale, so 1 at GUI scale 3 is a third of the size.

### Solution

Turn off **Use Custom Scale** in every profile that has it on (check General too), or raise the scale. Small custom dot art is small by design. Raise **Grid Size** with **Grid Resize Stretch** for that.

## A debug gizmo shows on the crosshair

Customize mode is on. Turn off **Customize**.

## Crosshair shows on the player in third person (F5)

When the custom crosshair (Enabled or the Normal profile) is off, PolyCrosshair falls back to the vanilla crosshair. That follows **Customize Vanilla Crosshair** and its own **Show in Third Person** setting. The profile's Show in Third Person does nothing while Enabled is off.

### Solution

* Turn on **Enabled** (General tab) and the Normal profile, then turn off the profile's **Show in Third Person**.
* If you use the vanilla crosshair, turn off **Show in Third Person** under Customize Vanilla Crosshair, or turn that section off.

## Fixed crosshair disappears near enemies

The saved crosshair config is bad. In the crosshair settings, click reset to default.

## Enemy crosshair never shows in Minemen duels

The server puts both duel players on one team, so PolyCrosshair treated the opponent as a friend.

Fixed in PolyCrosshair 2.1.0. Update (OneClient: restart the launcher). Delete any PolyCrosshair test jar you added by hand. If it still happens, open a support ticket with your latest.log from a Minemen match.

## Resource pack crosshair has a black square behind it (1.8.9)

PolyCrosshair drew the pack's crosshair without blending it. This can happen even with PolyCrosshair turned off, if **Customize Vanilla Crosshair** is still on. Known bug, being fixed. Open a support ticket with the name of the pack.

## Much lower FPS with PolyCrosshair

PolyCrosshair decoded the crosshair image again every frame. On a fast PC this cut FPS from thousands to about 1000.

### Solution

Fixed in PolyCrosshair 2.0.14. Update (OneClient: restart the launcher).

## Where did Invert Colors go?

PolyCrosshair 2.1.0 replaced it with **Blending**. Turn Blending on and set **Blend Mode** to **Invert** for the vanilla look. Opacity now works with it too.

## Friendly crosshair does not show on villagers, golems or axolotls

Fixed in PolyCrosshair 2.1.1. Update (OneClient: restart the launcher).

## Undo and Redo buttons stay grey in the crosshair editor

Fixed in PolyCrosshair 2.1.1. Update (OneClient: restart the launcher).

## Ready-made crosshairs

PolyCrosshair 2.1.1 adds 56 presets, including see-through ones. Update (OneClient: restart the launcher).

## Stuck on the loading screen and packs turned off with VulkanMod (1.21.1)

Known bug. Fixed in the next PolyCrosshair update. Restart the launcher once it is out.

## OneConfig keybinds stop working after a server switch

If the server moves you while your mouse is over the crosshair editor, OneConfig keybinds, including the menu key, stop working.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it. To get them back, open OneConfig with `/oneconfig` or its pause menu button.

## Attack indicator disappears with Crosshair Addons

It happens with **Customize Attack Indicator** on, as soon as Crosshair Addons shows an icon below the crosshair, such as its elytra icon.

Known bug. Fixed in the next PolyCrosshair update. Restart the launcher once it is out.

## Crosshairs from the old Forge version are missing or stretched

PolyCrosshair 2 does not load designs saved by the old 1.8.9 Forge version (1.0.x). Its **Export** button copied an image, and the new editor's Paste only takes text. A saved crosshair can also look stretched if you click it while **Grid Size** is not the one it was made on.

An update will import the old designs from your OneConfig folder, so keep that folder.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Set a different scale for each crosshair

In PolyCrosshair 2, the scale is set per tab, such as General or Enemy. The old version saved one for each design. A scale for each crosshair is being added back.

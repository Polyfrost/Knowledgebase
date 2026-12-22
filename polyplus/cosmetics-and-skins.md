---
description: Problems with PolyPlus cosmetics, emotes, the ping wheel and skins.
---

# Cosmetics, emotes and skins

## Emotes do not play

Emotes stay in the idle pose in the preview and in the world. **Cosmetics > Cosmetic Motion** is set to Off, which freezes emotes at their first frame.

### Solution

Known bug. Fixed in the next PolyPlus update. Restart the launcher once it is out.

## Legs show through boots while walking or sneaking

Fixed in PolyPlus 2.7.7. Update (OneClient: restart the launcher).

## Grey patch inside boot cosmetics

The pants layer of the skin (2D, or 3D skin layers) sits outside the boot and covers its sides.

### Solution

Fixed in PolyPlus 2.5.4. Boots now fit over the pants layer. Update (OneClient: restart the launcher).

## Capes look stretched with WaveyCapes

An unknown conflict with WaveyCapes on some setups.

### Solution

Known bug, being fixed. Open a support ticket with your `latest.log` so we can track it.

## Essential sweater shows skin layers over it

3D skin layers draw over the Essential cosmetic.

### Solution

Known incompatibility, being looked at. Open a support ticket with your `latest.log` so we can track it.

## All head styles look the same

Head styles use the second skin layer (the hat layer). A skin without it looks the same in every style.

### Solution

Use a skin with a hat layer.

## Ping wheel takes a moment to open

This is intended. Hold the key for 350 ms and the wheel opens.

## Ping wheel invisible on 1.8.9

A PolyCompose drawing bug.

### Solution

Update PolyCompose to a version newer than 3.0.10.

## Emote or ping wheel glass looks square

The wheel used the theme's corner shape, so it turned square with a square-corner theme.

### Solution

Known bug. Fixed in the next OneConfig update. Restart the launcher once it is out.

## Head icons show the default or old skin

The small 2D heads in the PolyPlus menus show the default skin, or keep the old skin after you change it. The 3D model is right. Seen on 26.4.

* **Default skin on 26.4:** fixed in PolyPlus 2.7.7 with PolyCompose 3.2.2. Update (OneClient: restart the launcher).
* **Old skin after you change it:** known bug, being fixed. Open a support ticket with your latest.log.
* **Your own head shows the previous account after switching accounts:** known bug. Fixed in the next OneConfig update. Restart the launcher once it is out.

## Alt account skin does not change

The mods `skinchanger` and `secureskins` keep the old skin. Stream Hider also keeps the skin of the first account you played on during that game session.

### Solution

Known bug, being fixed. Open a support ticket with your `latest.log` so we can track it.

## Skin change fails with 429

Error: `429`

Mojang limits how often you can change your skin.

### Solution

Wait a while and try again.

## Skin shows as the default skin with Simple Nick Hider

Simple Nick Hider's "hide skin" option shows the default skin.

### Solution

Turn off "hide skin" in Simple Nick Hider.

## Unequipping a glove pair only removes one glove

Fixed in PolyPlus 2.7.7. Update (OneClient: restart the launcher).

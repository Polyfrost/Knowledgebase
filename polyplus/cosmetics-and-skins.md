---
description: Problems with PolyPlus cosmetics, emotes, the ping wheel and skins.
---

# Cosmetics, emotes and skins

## Emotes do not play

Emotes stay in the idle pose in the preview and in the world. **Cosmetics > Cosmetic Motion** is set to Off, which freezes emotes at their first frame.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Legs show through boots while walking or sneaking

Fixed in PolyPlus 2.7.7. Update (OneClient: restart the launcher).

## Capes look stretched with WaveyCapes

OneClient replaced Wavey Capes with Better Cloaks, which animates capes itself. Restart the launcher to get it.

If you added Wavey Capes yourself, remove it, since Better Cloaks already does the same job.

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

## Emote or ping wheel glass looks square

The wheel uses the theme's corner shape, so it turns square with a square-corner theme.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Head icons show the default or old skin

The small 2D heads in the PolyPlus menus show the default skin, or keep the old skin after you change it. The 3D model is right. Seen on 26.4.

* **Default skin on 26.4:** fixed in PolyPlus 2.7.7 with PolyCompose 3.2.2. Update (OneClient: restart the launcher).
* **Old skin after you change it, also in the tab list:** fixed in PolyPlus 2.8.1. Update (OneClient: restart the launcher).
* **Your own head shows the previous account after switching accounts:** fixed in OneConfig 1.13.0. Update (OneClient: restart the launcher).
* **Default skin, or a skin the server gave you, stays after leaving a server:** fixed in PolyCompose 3.3.0. Update (OneClient: restart the launcher).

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

## Your avatar in the main menu is black and pink with Stream Hider (1.21.11 and newer)

It happens when Stream Hider shows the default skin instead of yours.

Known bug. Fixed in the next PolyPlus update. Restart the launcher once it is out.

## Unequipping a glove pair only removes one glove

Fixed in PolyPlus 2.7.7. Update (OneClient: restart the launcher).

## Classic (wide arm) skin turns slim

The bundled Black Bar Concealer changes a classic skin to slim when the outer pixels of its arms are empty.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## OptiFine, MinecraftCapes or Cosmetica capes missing from the Capes page

PolyPlus 2.8.0 removed those sections. Better Cloaks now shows capes from outside cape services. It ships with OneClient, and its section on the Capes page has a button that opens its settings.

## Minecraft cape shows instead of a cape from another cape mod

Fixed in PolyPlus 2.8.0. Update (OneClient: restart the launcher).

## The Add skin panel only shows the file name

After you pick a skin file, the panel does not show the skin. A preview and a clear "Skin added" message are being added.

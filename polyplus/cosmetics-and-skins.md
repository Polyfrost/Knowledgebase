---
description: Problems with PolyPlus cosmetics, emotes, the ping wheel and skins.
---

# Cosmetics, emotes and skins

## Emotes do not play

Emotes stay in the idle pose in the preview and in the world. **Cosmetics > Cosmetic Motion** is set to Off, which freezes emotes at their first frame.

### Workaround

Set Cosmetic Motion to Reduced or Full. A PolyPlus update lets emotes play with Motion set to Off.

## Grey patch inside boot cosmetics

The pants layer of the skin (2D, or 3D skin layers) sits outside the boot and covers its sides.

### Solution

Fixed in PolyPlus 2.5.4. Boots now fit over the pants layer. Update (OneClient: restart the launcher). On older versions, turn off **Pants** in Skin Customization.

## Capes look stretched with WaveyCapes

An unknown conflict with WaveyCapes on some setups.

### Workaround

Disable WaveyCapes.

## Essential sweater shows skin layers over it

3D skin layers draw over the Essential cosmetic.

### Workaround

Turn skin layers off.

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

### Workaround

Use a rounded theme. The fix ships in a OneConfig design update.

## Alt account skin does not change

The third-party mods `skinchanger` and `secureskins` keep the old skin.

### Solution

Remove skinchanger and secureskins.

## Skin change fails with 429

Error: `429`

Mojang limits how often you can change your skin.

### Solution

Wait a while and try again.

## Skin shows as the default skin with Simple Nick Hider

Simple Nick Hider's "hide skin" option shows the default skin.

### Solution

Turn off "hide skin" in Simple Nick Hider.

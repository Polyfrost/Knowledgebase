---
description: Known VanillaHUD issues, which version fixes them, and workarounds.
---

# VanillaHUD known issues

Most of these are fixed in a newer VanillaHUD. In OneClient, restart the launcher to get the latest bundled version. If you added a VanillaHUD test jar by hand, delete it once the fix is released.

## Low FPS from the action bar or title (1.21)

VanillaHUD rendered the action bar and title every frame. It costs the most on weak integrated GPUs.

Fixed in VanillaHUD 3.5.17. Update (OneClient: restart the launcher).

## Resource pack animations frozen (hearts, hotbar, HUD sprites, particles)

VanillaHUD 3.5.12 to 3.5.21 drew HUD sprites from the first animation frame only, so animated pack textures stopped moving.

Fixed in VanillaHUD 3.5.22. Update (OneClient: restart the launcher).

## Hotbar item icons blank (enchanted items show only the durability bar)

VanillaHUD 3.5.20 and 3.5.21 drew enchanted items through PolyCompose's icon atlas, which could come out blank with some packs.

Fixed in VanillaHUD 3.5.22 and PolyCompose 3.1.2. Update (OneClient: restart the launcher). If icons are still blank, send your `latest.log`.

## `NoClassDefFoundError: ...PolyItemIconKt` (1.8.9)

An old VanillaHUD is running against a newer OneConfig.

### Solution

Update all mods through the launcher so VanillaHUD and OneConfig match.

## Hearts, armor, hunger or XP bars show in creative, spectator or after death

With Gnetum installed, older VanillaHUD kept the last frame's status bars after a game mode change. The XP level could also stay after rejoining.

Fixed in VanillaHUD 3.5.14. Update (OneClient: restart the launcher).

## Effect Timer Plus or Status Effect Bars drawn on the wrong row

VanillaHUD drew those mods' timers and bars at the vanilla debuff row.

Fixed in VanillaHUD 3.5.20. Update (OneClient: restart the launcher).

## Scoreboard rows overlap or show 1px lines (1.8.9)

A stale row count cache.

Fixed in VanillaHUD 3.5.18. Update (OneClient: restart the launcher) and delete any VanillaHUD test jar.

## Subtitles only show in the HUD editor

The vanilla **Show Subtitles** option is off. The HUD editor preview always shows the box, so it looks enabled.

### Solution

Turn on Options > Accessibility > Show Subtitles.

## Vanilla HUDs (scoreboard, chat, tab, action bar) unlocked after an update

A VanillaHUD config migration unlocked all VanillaHUD HUDs once, so they get dragged by accident in the HUD editor.

### Solution

Lock them again with the lock icon in the HUD editor toolbar. Locked HUDs cannot be picked or dragged.

## Hotbar, hearts, hunger and XP bar missing unless a menu is open (Exordium)

The OneClient log says `Problematic mod installed: Exordium`. Exordium skips HUD frames, and VanillaHUD then caches an empty HUD. Exordium turns itself off while a screen is open, which is why the HUD comes back then. The hotbar can also flicker, or its slot outlines can float in the sky.

### Solution

Fixed in VanillaHUD 3.5.24. Update (OneClient: restart the launcher).

## Tab list goes off the top of the screen (1.8.9)

The tab list grows upwards from where you placed it, so a long list can push its header off the screen. In the HUD editor it shows as one small line, `Tab List (hold Tab)`, so it is easy to miss.

### Solution

Known bug, being fixed. Until then, open the HUD editor, hold Tab to see the full list, and drag it lower.

## Names cut off in the tab list when the HUD is scaled down

On servers with many columns, a tab list scaled below 1 gets squashed too much and cuts the ends of names. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Redaction hotbar draws over items, or slot numbers draw in front (26.3)

VanillaHUD draws parts of Redaction's hotbar in the wrong order. With slot numbers set to **Behind Items**, they still draw in front. Known bug, being fixed.

## Scoreboard flashes every few frames (Intel iGPU, Gnetum)

Cause not pinned down. Gnetum's HUD frame skipping is a suspect.

### Solution

Known bug, being fixed. Open a support ticket with your `latest.log` so we can track it.

## Bold or coloured text overlaps with SkyOcean

SkyOcean text replacements strip formatting codes, so VanillaHUD measures bold text too narrow.

### Solution

Known incompatibility, being fixed. Open a support ticket with your `latest.log` so we can track it.

## First heart one pixel wider

Fixed in VanillaHUD 3.5.24. Update (OneClient: restart the launcher).

## Fixed in VanillaHUD 3.5.24

Update (OneClient: restart the launcher).

* **Old food icons stay under mount hearts while riding** (with Gnetum).
* **Tab list header lines with player heads fade out of sync or look darker.**
* **Tab list names and scoreboard lines look dimmed on servers with custom fonts.**
* **SmoothHud's sliding hotbar highlight does nothing.**
* **HUD editor: boss bar fill jitters (1.8.9), or picker tiles are clipped.**

## Fixed in an upcoming VanillaHUD release

These were confirmed fixed in test builds. Update once the release is out (OneClient: restart the launcher).

* **Poppins font not centred in Title, Subtitle or Action Bar HUDs (1.8.9).**
* **SkyHanni replaced words overlap in the tab list or scoreboard.**

## HUD layout lost after importing a OneConfig profile

VanillaHUD kept some state outside the exported profile, so importing re-ran old migrations and moved HUDs to the top left corner.

### Solution

A fix is in progress. Once it is released, update VanillaHUD on both PCs, export the profile again, delete the broken imported profile and import the new export. Profiles exported with the broken version stay broken.

## Tab list runs off both screen edges with "Don't Squash Long Names"

On servers with many players, the tab list is wider than the screen: heads on the left and pings on the right are cut off. With **Don't Squash Long Names** on, VanillaHUD skips the width limit and nothing shrinks the list to fit.

Known bug, being fixed. The fix will draw the whole list smaller when it does not fit. Open a support ticket with your latest.log so we can track it.

## Hotbar shows the old item count after eating (1.8.9)

Fixed in VanillaHUD 3.5.26. Update (OneClient: restart the launcher).

## Tab list ignores its text shadow setting (1.8.9)

Fixed in VanillaHUD 3.5.26. Update (OneClient: restart the launcher).

## No HUD previews in Edit HUD from the title screen

Since VanillaHUD 3.5.26, HUD previews show in Edit HUD even without a world. Update (OneClient: restart the launcher).

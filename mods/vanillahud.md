---
description: Known VanillaHUD issues, which version fixes them, and workarounds.
---

# VanillaHUD known issues

Most of these are fixed in a newer VanillaHUD. In OneClient, restart the launcher to get the latest bundled version. If you added a VanillaHUD test jar by hand, delete it once the fix is released.

## `NoClassDefFoundError: ...PolyItemIconKt` (1.8.9)

An old VanillaHUD is running against a newer OneConfig.

### Solution

Update all mods through the launcher so VanillaHUD and OneConfig match.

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

Known bug, being fixed. Until then, open the HUD editor, hold Tab to see the full list, and drag it lower. In the next VanillaHUD update the editor always shows the list with up to 5 players.

## Names cut off in the tab list when the HUD is scaled down

Fixed in VanillaHUD 3.5.27. Update (OneClient: restart the launcher).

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

## HUD layout lost after importing a OneConfig profile

VanillaHUD kept some state outside the exported profile, so importing re-ran old migrations and moved HUDs to the top left corner.

### Solution

A fix is in progress. Once it is released, update VanillaHUD on both PCs, export the profile again, delete the broken imported profile and import the new export. Profiles exported with the broken version stay broken.

## Tab list runs off both screen edges with "Don't Squash Long Names"

Fixed in VanillaHUD 3.5.27: the whole list is drawn smaller when it does not fit. Update (OneClient: restart the launcher).

## Hotbar shows the old item count after eating (1.8.9)

Fixed in VanillaHUD 3.5.26. Update (OneClient: restart the launcher).

## Tab list ignores its text shadow setting (1.8.9)

Fixed in VanillaHUD 3.5.26. Update (OneClient: restart the launcher).

## No HUD previews in Edit HUD from the title screen

Since VanillaHUD 3.5.26, HUD previews show in Edit HUD even without a world. Update (OneClient: restart the launcher).

## Fixed in VanillaHUD 3.5.27

Update (OneClient: restart the launcher).

* **Words changed by SkyHanni's Visual Words do not show, or overlap, in the tab list and scoreboard.**
* **HUDs flicker with Gnetum when you open or close the inventory.**
* **The item name and action bar are covered by extra heart rows.**
* **The tab list jumps to another height in game after you drop it in the middle of the screen.**
* **HUD text in a server's resource pack font is misplaced with a text case, bold or Poppins selected.**
* **The hotbar and held item previews are empty in Edit HUD while in spectator mode.**

## Hotbar Text > Size no longer resizes the whole hotbar

Since VanillaHUD 3.5.27, **Text > Size** only scales the stack counts. Use **Scale** or the corner handles to resize the hotbar.

## Simple Voice Chat icons disappear with a hidden HUD (1.21.1)

Hiding a HUD such as the status effects also hid what other mods draw with it.

Known bug. Fixed in the next VanillaHUD update. Restart the launcher once it is out.

## Scoreboard and held item name positions (1.8.9)

* **A scoreboard anchored to Middle Right drifts up when its height changes.**
* **The held item name moves after every restart, even when locked.**

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Tab list background is one pixel short on the right

It happens when the rows are an odd number of pixels wide.

Known bug. Fixed in the next VanillaHUD update. Restart the launcher once it is out.

## Item counts in the hotbar are missing

The stack numbers are gone, but durability bars still show. This happens when the hotbar's text shadow is off. Seen on 1.21.11 and 26.3 with VanillaHUD 3.5.27. The numbers can come back after F3+T and then go away again.

Known bug. Fixed in the next VanillaHUD update. Restart the launcher once it is out.

## Tab list looks wrong for a moment when it opens (1.8.9)

The first frames can show a box without names, or names that stick out on the left.

Known bug. Fixed in the next VanillaHUD update. Restart the launcher once it is out.

## Dark band and squashed HUD on Hypixel Ravengard

A dark band crosses the screen, and the hearts or hotbar look squashed. The server draws its HUD with shaders in its resource pack, and VanillaHUD draws around them.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Hearts and armor sit 10 pixels too high after your max health changes

When the number of heart rows changes, VanillaHUD can save a wrong position for the Health HUD.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it. The fix does not repair a position that was already saved wrong, so reset Health once in the HUD editor after that update.

## Tab list names are cut off when the ping is hidden

The name still leaves room for the ping bars that are not there.

Known bug. Fixed in the next VanillaHUD update. Restart the launcher once it is out.

## Fixed in the next VanillaHUD update

Restart the launcher once it is out.

* **Hearts, armor, hunger and other bars leave the screen when the hotbar is docked to the top, left or right.** They go back to their usual place at the bottom.
* **The Side option of the experience and status bars puts them in the wrong place.**
* **The log fills up while the F3 profiler is open (1.21.1).**
* **The tab list is empty when the player list key is a mouse button (1.8.9).**
* **Some server name tags show only their background with Polydium installed.**
* **Words changed by SkyHanni's Visual Words switch back to the original with Polydium installed.**
* **A hidden HUD does not show when you press its visibility key.**
* **Text in a server's own font stays on screen when you hide its HUD with a key.**
* **Holding Tab in the HUD editor to see the tab list also jumps between buttons.**

## Held item name and other text sit left of center with Poppins (1.8.9)

It also affects the action bar, title and subtitle, and bold text. Argentum 1.3.2 changed how text width is measured, so VanillaHUD uses the wrong width.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Extra heart rows still cover the item name or action bar

VanillaHUD 3.5.27 moves this text up, but not if you moved it, resized it or changed its anchor in the HUD editor.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Text sits 1 pixel too low in its background with Poppins

It affects the held item name, action bar, title and subtitle.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Hotwire turns VanillaHUD off with clientcommands installed

The log shows a `NullPointerException` in `SimpleWaypointsImpl` while VanillaHUD draws its HUD preview outside a world.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The held item name jumps sideways for a moment when you switch items

The old name shows for one frame at the new name's position. The action bar and scoreboard can do this too.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

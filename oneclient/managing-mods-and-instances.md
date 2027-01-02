---
description: How to add, update, remove and import mods, modpacks and instances in OneClient, and why some mods come back or turn off.
---

# Managing mods and instances

## Hit colour and hitbox mods are already included

You do not need to install a hit colour or hitbox mod. Hit colour is in OverflowAnimations (**Other > Hit Color Style**), and custom hitboxes are in PolyHitbox. Both ship with OneClient.

If you added the Custom Hitboxes mod, remove it. PolyHitbox does the same job, and drawing hitboxes twice costs FPS.

## BedWars, SkyWars and Duels stats in the tab list (1.8.9)

You do not need to install a mod for stars. HyInfo is in the 1.8.9 **QoL** bundle. On Hypixel it can show BedWars stars, SkyWars stars and the Duels division in the tab list and above name tags. Turn on what you want in its settings.

## OneClient mods gone on a 1.21.10 instance

OneClient no longer ships 1.21.10. On the next launch, a 1.21.10 instance loses its OneClient mods and starts as plain Fabric.

### Solution

Fixed in OneClient 2.16.0. It brings the removed mods back and keeps them on retired versions. Update the launcher and launch the instance again.

To move to a supported version instead, create a new instance on 1.21.11 or newer. Copy `saves`, `servers.dat` and any mods you added yourself from the old instance.

## Adding your own mods

Yes, you can add your own mods to any instance.

* Drag the jar onto the launcher window, or use **Add from file** in the instance's Mods tab.
* If the pack already ships that mod (for example a test build from a developer), add your jar next to the bundled one and do not delete the bundled jar. The launcher loads whichever copy is newer. Deleting the bundled jar switches the bundled mod off, and it stays off until you turn it back on, even after a fixed version ships.
* You can turn off OneClient's mods. To start clean, make a new instance without the OneClient mods and add your own.

Some mods are not in every pack. For example, Litematica is not bundled for 26.3: add Litematica and malilib yourself from the instance's Mods tab. Vitrail is not coming to OneClient; use Iris for shaders.

## Updating mods or picking a version

* **All mods:** Instance Settings > **Check for Updates**. Update each row, or Proceed to update all.
* **One mod:** right-click the mod > **Check for update**.
* **A specific version:** right-click the mod > **View in browser** > Versions > Install the version you want. It replaces the installed one.

Mods that come with the pack are updated with the pack. Your configs stay when OneClient updates bundled mods.

For an instance made from a modpack, **Check for Updates** can say `No updates found` although the modpack has a newer version, because it does not check the modpack itself. Known bug, being fixed.

## Removing mods

Use the launcher, not the file explorer. The launcher keeps its own list of installed mods and rebuilds the mods folder from that list at every launch.

* Deleting a jar by hand does not remove it. A bundled mod is switched off instead ("...has been switched off. Turn it back on in OneClient to restore it."), and the mod browser still says "Installed".
* Turning a mod off and on, or deleting the file by hand, keeps it on the list, so it comes back at launch.
* On OneClient 2.14.1, mods deleted by hand can come back as `.jar.disabled` on every launch.

### Solution

Use the mod's **Delete** / **Remove** action in the launcher, then launch once. If your jar replaced a bundled one (for example a custom PolyPlus jar) and you deleted or turned off the bundled jar for it, the bundled mod stays off. Turn it back on in the Mods tab.

To clear greyed-out "Local file" cards left after deleting jars by hand, delete them from the mod card menu. To bring back a switched-off bundled mod, use the card toggle or the Enable button in the browser. If you deleted a bundled mod in the launcher, open the instance's Mods page > **Deleted** tab and click **Restore**. Verify Files does not bring it back.

### Old mods come back after you replaced everything in the mods folder

If three or more mods go missing at once, the launcher thinks the folder is broken and restores them, even if you pasted in your own mods. Remove them in the launcher instead.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

### A restored mod says a library is missing

Restoring a bundled mod does not bring back the hidden libraries it needs, such as LibJF, Resourceful Config or ZConfig. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Hand-added copies of bundled mods

A hand-added jar of a mod the pack already ships (for example a test build from a developer) causes trouble:

* If you deleted the bundled jar to add yours, the bundled mod is switched off. It still updates, but stays off, so your old jar keeps loading and old bugs stay.
* A hand-added VanillaHUD can show an update popup every launch.
* The launcher does not update jars you added by hand.

### Solution

Once a fix is released, delete hand-added copies of bundled mods, turn the bundled mod back on in the Mods tab if it is off, and restart the launcher. If you still need your copy, add it again after the update. For crashes caused by this, see [Game crashes or will not launch](game-wont-launch.md).

## Custom instance has no OneClient features

Symptoms: no OneClient main menu, no Right Shift menu or socials, no performance mods (Slipstream, Ixeris, ModernFix, Gnetum), or no bundle categories in the Mods tab.

The instance does not use OneClient bundles (custom or imported instance).

### Solution

* Instance > Settings > **OneClient Features** > Turn On. Pick the optional bundles on the next launch, then turn on the Performance section in the Mods tab.
* Or play the stock instance (for example "1.21.11 Fabric") and drag your own mods into it.
* At minimum, add OneConfig (and PolyPlus for socials) to the instance.

## Launch button greyed out ("syncing")

The launcher syncs the modpack bundles at startup and keeps Launch disabled until it is done. You may also see `No bundles ship for this version yet.`

### Solution

Wait for the sync to finish. Launch turns back on by itself. If it does not, restart the launcher. A server-side cause of long syncs was fixed.

## Importing modpacks and other launchers

* **Modpack file:** download the CurseForge `.zip` or Modrinth `.mrpack`, then New Instance > Modpack > Import a file. Do not copy its mods into an existing instance, and do not put the modpack file in the `mods` folder. Nothing loads from there.
* **Prism Launcher or Modrinth App:** use **Import instances** and pick the instance.
* **Old resource packs show up after importing from Minecraft:** the import copies every pack in the vanilla launcher's `resourcepacks` folder, including ones you no longer use. Delete them from the instance's resource packs.
* **Share an instance:** open the instance page > Share > save as file. Tick **Include settings** to export settings too. Import that file in the launcher.
  * Share codes only work up to 50 MB (the launcher shows this as 52428800 bytes until the next launcher update). For a bigger instance, use **Save as file**.
  * An export has mods, resource packs, shaders and settings, but no worlds. Copy the instance's `saves` folder by hand to move worlds, and the `xaero` folder to move Xaero's waypoints and maps.

### Imported pack keeps old versions of performance mods

If the imported pack has its own copy of a mod that OneClient also ships (for example an old Sodium or ImmediatelyFast), OneClient does not replace it with its newer one. This can cause low FPS or missing fixes. The game can also refuse to start, because the pack's old Fabric API or Entity Texture Features is too old for OneClient's mods.

Known bug, being fixed. Open a support ticket with your latest.log.

### "Invalid URL: relative URL without a base"

Error: `Install failed — Invalid URL: relative URL without a base`

The mod or modpack author turned off third-party downloads on CurseForge, so CurseForge gives the launcher no download link.

* **For a mod:** download the file from its CurseForge page in your browser and add it to the instance's mods folder by hand.
* **For a modpack:** OneClient 2.16.0 and newer let you download the blocked files by hand during the install. Update the launcher.

## Moving to a newer Minecraft version

You do not update an instance in place. Each version is its own instance: pick the new version (for example 26.4) in the version list. Settings carry over because instances share the game folder by default, and migrating an instance copies its settings too (OneClient 2.16.0 and newer). Mods you added yourself are not moved automatically yet.

### 26.4.1 says 26.4 servers are incompatible

Fixed in PolyPlus 2.7.6. Players on 26.4.1 can join 26.4 servers. Version 2.7.5 already did this for most servers, 2.7.6 adds more, such as MCC Island. Update (OneClient: restart the launcher).

### 26.4.1 instance still has old 26.4 mods and crashes

After moving from 26.4 to 26.4.1, bundled mods such as Lithium 0.27.0 or Iris 1.12.4 were never updated, and the game crashed at launch. Fixed in OneClient 2.16.0. Update the launcher, then launch again. If the launcher cannot update itself on a Mac, see [Installing and updating](installing-and-updating.md).

### Settings not copied when the old instance has no mods

Migrating an instance without any mods to move skips copying its settings. Known bug, being fixed.

### No option to copy settings when migrating

The migrate window only shows **Copy settings and configs** when the two instances have separate game folders. If they share one, your settings and keybinds are already in both.

## Changing the game folder

OneClient copies your vanilla `.minecraft` only once, during onboarding.

* **Per instance:** instance settings > **Game Directory** (dedicated, shared, or a new shared one).
* **Whole launcher:** Launcher settings > Folders and files > **Launcher Folder**.

A new game folder starts with fresh options, so set your settings again.

Switching an instance from Shared to Dedicated makes your configs, servers and worlds seem to vanish. Nothing is deleted: they stay in the shared folder. Switch back to Shared to get them back.

### Litematica opens the wrong schematics folder

After switching an instance from Shared to Dedicated, or importing from another launcher, Litematica keeps the old folder path. In the load browser, go to the root and open the instance's `schematics` folder, or delete `last_directories` from `config/litematica/litematica_*.json`. A launcher fix is in progress.

## Resource packs show up switched off, under their Modrinth names

Known bug, being fixed. Turn them back on in the instance's resource packs.

## Local resource packs show a "?" icon and raw `§` codes in the name

Fixed in OneClient 2.15.0. Update (OneClient: restart the launcher). A few packs can still show "?" on 2.15.0. Known bug, being fixed. Open a support ticket with the pack zip.

## Server playtime in the stats is far too low

Only the first few seconds of each join are counted. Known bug, being fixed. Playtime that was already missed will not be added back.

## Screenshot and world dates are off by a few hours

The launcher shows them in UTC, not in your time zone. Known bug, being fixed.

## Mods show the wrong version after downloading

Mods were left over from an older install or added to the wrong instance.

### Solution

Run the OneClient migration for the instance. If it still happens, this is a known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Bundled mods stay old or go missing after an update

* **Optional mods you turned on stop updating** after the instance moves to a new Minecraft version.
* **Your own copy of a mod is turned off** before the newer bundled one has finished downloading, so neither is on.

Fixed in OneClient launcher 2.16.1. Restart the launcher to update it.

## "This instance is up to date" but the modpack is old

In an instance made from a modpack, such as the OneClient modpack from Modrinth, **Check for Updates** does not check the modpack itself.

### Solution

Open the instance's settings, scroll down to **Modpack Updates** and update there. A fix for **Check for Updates** is being made.

## Using the OneClient pack in Prism or other launchers

* **1.21.1 and newer:** in your launcher, Add Instance > Modrinth > search "oneclient" and install the OneClient modpack. Instances made without the Modrinth pack link never update. Your old instance stays as it is. To move over, copy `saves`, `servers.dat` and any mods you added yourself into the new instance.
* **Prism:** to update, reimport the pack from its link. Do not use Prism's own update-mods, it can crash the game.
* **1.8.9 Prism/MultiMC zip:** it has no auto-update. Import the new zip as another instance, then copy `config`, `resourcepacks`, `options.txt` and `servers.dat` from the old one.

## Copy settings and keybinds to a Forge instance

Migrate only works between instances with the same loader. Close both games, then copy `options.txt` from your instance folder into the Forge instance's folder. Use the same Minecraft version for both.

## A resource pack or shader shows up in the Mods tab

It was added from the Mods tab, so the launcher stored it as a mod. From the next launcher update, adding the same file again moves it to the right tab.

## Import a world from a zip

The launcher cannot do this yet. The next launcher update adds **Import World** to the Worlds page. Until then, unzip the world into the instance's `saves` folder. The folder button on the Worlds page opens it. The folder button at the top of the instance can open a different folder.

## A mod I turned off still loads in game

You probably have two copies: the one from the bundle and one you added yourself. Turning off one leaves the other on. Search for the mod in the instance's Mods tab, delete your own copy and turn off the bundled one.

The launcher does not show this clearly yet. Known bug, being fixed.

## Keybinds are not copied to a new instance

A new modded instance, such as Forge, starts with default settings. Until the launcher can copy them, see [Copy settings and keybinds to a Forge instance](#copy-settings-and-keybinds-to-a-forge-instance).

## A resource pack you added shows in the Mods tab

A pack zip that was once added as a mod keeps that type, also when you add it again under Textures. The game then does not list it as a resource pack.

Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out.

## The launcher freezes when you open the Screenshots tab

It happens with a lot of screenshots, such as 3000, because the launcher loads all of them at once.

Known bug, being fixed. Open a support ticket with your launcher log.

## The launcher freezes when you open the log list or the Litematica tab

It happens in instances with very many logs or schematics, because the launcher loads the whole list at once.

Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out.

## Play two instances at the same time

You can run two at once. Duplicate the instance, then set the copy to its own folder: instance settings > **Game Directory** > Dedicated.

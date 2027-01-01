---
description: OneConfig errors, crashes and hangs, and how to fix them.
---

# Errors and crashes

## "Incompatible mods": needs a newer Fabric Language Kotlin

`requires fabric-language-kotlin 1.14.1+kotlin.2.4.20`

An old Fabric Language Kotlin jar was left in the mods folder when installing OneConfig on its own. Seen on Android launchers too.

### Solution

Delete the old Fabric Language Kotlin jar and install the current version.

## "Incompatible mods": VanillaHUD needs a newer OneConfig

Fabric says VanillaHUD requires a newer OneConfig (for example 1.10.3+). An old OneConfig jar added by hand is in the mods folder.

### Solution

Delete any jars you added by hand to the mods folder and restart the launcher so the bundled versions load.

## OneConfig "failed to download", or `ClassNotFoundException` for `OneConfigTweaker` (1.8.9 Forge)

`"autoUpdate": false` in the instance's `OneConfig/OneConfig.json` stops the loader from loading OneConfig at all, so the game will not start. Known bug, being fixed.

To start the game until the fix is out, set `"autoUpdate": true` in that file. If it still fails, open a support ticket with your latest.log.

## Tab completion stops working until chat is reopened (1.8.9)

If the server or proxy skips one tab completion reply, every later completion is dropped until chat is reopened.

### Workaround

Close and reopen chat to get completions back.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## SkyHanni 9.9.0 or newer does not start on 26.x

SkyHanni failed to start unless the standalone Hypixel Mod API was installed. OneConfig shipped an older nested copy of it.

Fixed in OneConfig 1.13.0. Update (OneClient: restart the launcher).

## Controlify on/off switch does nothing

On Controlify 4.0.0 and newer the on/off switch on its mod card did nothing. On older versions the controller did not come back after switching it on again.

Fixed in OneConfig 1.13.0. Update (OneClient: restart the launcher).

## A mod's settings reset after removing another mod

A saved option that needs the removed mod made the whole config go back to defaults, for example DamageTint after removing OverflowAnimations.

Fixed in OneConfig 1.13.0. Update (OneClient: restart the launcher). Only that option now uses its default, and its saved value comes back with the mod.

## The game freezes when a setting is saved on a slow drive

Some settings are written to the disk while the game waits. On a slow drive this can freeze the game for many seconds.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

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

## "The UI hit a rendering error and had to close" (Mint)

`The UI hit a rendering error and had to close.`

The log shows `NoClassDefFoundError: org/polyfrost/oneconfig/api/ui/v1/item/PolyItemIconKt`. Mint uses an API that OneConfig 1.10 removed, so its HUD preview crashes the menu. Typing in the Mods filter can trigger it, and the filter is remembered, so every reopen crashes again.

### Solution

Fixed in OneConfig 1.11.0. Update (OneClient: restart the launcher), then clear the Mods filter.

## Grey screen with TierTagger

Clicking the TierTagger tier list button gives a grey screen.

### Solution

Fixed in OneConfig 1.10.1. Update.

## Game hangs on quit with FastQuit

OneConfig's config save on shutdown blocked with FastQuit.

### Solution

Fixed in OneConfig 1.10.0. Update.

## ModMenu or pack repository errors on 1.8.9 (Ornithe)

Errors mention `ModMenuEntrypoint`, or `Mixin_PackRepository` conflicts with OSL, or the resource pack repository crashes with a newer OSL resource-loader.

### Solution

Fixed in OneConfig 1.10.0. Update.

## Crash in NotificationsManager

`NotificationsManager.mutate`

### Solution

Fixed in OneConfig 1.8.0. Update.

## Log spam with SkyHanni or SkySoft

Repeated config watcher lines in the log. OneConfig logged every config write other mods made. This is log spam only, it does not cause lag.

### Solution

Fixed in OneConfig 1.10.0. Update and restart the launcher.

## OneConfig "failed to download", or `ClassNotFoundException` for `OneConfigTweaker` (1.8.9 Forge)

`"autoUpdate": false` in the instance's `OneConfig/OneConfig.json` stops the loader from loading OneConfig at all, so the game will not start. Known bug, being fixed.

To start the game until the fix is out, set `"autoUpdate": true` in that file. If it still fails, open a support ticket with your latest.log.

## Tab completion stops working until chat is reopened (1.8.9)

If the server or proxy skips one tab completion reply, every later completion is dropped until chat is reopened.

### Workaround

Close and reopen chat to get completions back. A fix is coming in the next OneConfig release (after 1.11.1).

## SkyHanni 9.9.0 or newer does not start on 26.x

SkyHanni fails to start unless the standalone Hypixel Mod API is installed. OneConfig ships an older nested copy of it.

Known bug. Fixed in the next OneConfig update. Restart the launcher once it is out.

## Controlify on/off switch does nothing

On Controlify 4.0.0 and newer the on/off switch on its mod card does nothing. On older versions the controller does not come back after switching it on again.

Known bug. Fixed in the next OneConfig update. Restart the launcher once it is out.

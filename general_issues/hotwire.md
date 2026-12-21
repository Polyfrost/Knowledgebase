---
description: Known Hotwire issues, which version fixes them, and how to get the real crash when Hotwire hides it.
---

# Hotwire issues

Hotwire catches crashes and turns off the mod that caused them, so the game keeps running. That also means it can hide the real error. In OneClient, restart the launcher to update Hotwire.

## Crash on save or pause: `this.hotwire$known is null`

`NullPointerException: this.hotwire$known is null` in `ServerRecipeBook.pack`. A bug in Hotwire 0.9.7-beta's recipe book code crashes the integrated server on every save. Because of this, singleplayer progress can reset and the log says `Failed to save player data`.

Fixed in Hotwire 0.9.7.1-beta. Update (OneClient: restart the launcher). Progress already lost in that world cannot be restored.

## Game hangs on startup after `EssentialPatcher ... Registering mixin config`

Game output stops and the process stays open. Hotwire scanned the whole config folder on every start, which is very slow with a huge config folder (tens of thousands of files).

Fixed in Hotwire 0.9.7.2. Update (OneClient: restart the launcher).

## Lower FPS on Intel Xe

Hotwire's checks ran on every call, about 6% of the render thread.

Fixed in Hotwire 0.9.6.2. Update (OneClient: restart the launcher).

## Game hangs, or `ended the world's join part way`

Log line: `[Hotwire] a throw the crash net kept ended the world's join part way, so the world is left`. Hotwire swallowed an exception from another mod, so the real error never shows.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Multiplayer will not connect or the multiplayer screen breaks

Seen as `NoSuchMethodError ... createEntry$cherishedworlds_...` followed by Essential's `lateinit property essentialServerList has not been initialized`, or a crash in Essential's multiplayer screen. Hotwire toggling mods while the game runs can leave another mod half loaded. Old Hotwire 0.9.6.x had more of these. Hotwire 0.9.7.4 also fixes a message box on shutdown.

Known bug, being fixed. Update Hotwire (OneClient: restart the launcher). If it still happens, open a support ticket with your latest.log so we can track it.

## Hotwire opens by itself over the main menu after a crash

Fixed in PolyPlus 2.7.9. Update (OneClient: restart the launcher).

## Hotwire turned off a mod

If Hotwire turned off a mod you added such as Bobby (`NullPointerException` in Bobby `Worlds.processMerge`), the bug is in that mod or in a mod it clashes with, not in Hotwire. The Bobby crash (Dynamic Multi World, when several worlds merge) is fixed in Polydium 1.4.47, so update and turn Bobby back on. For other mods, leave it off or update it. See [Known mod conflicts](../oneclient/mod-conflicts.md).

If it turned off a mod OneClient ships, such as wWaypoints, that is a known bug, being fixed. Open a support ticket with your latest.log so we can track it.

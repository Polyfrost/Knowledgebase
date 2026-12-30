---
description: Known Hotwire issues, which version fixes them, and how to get the real crash when Hotwire hides it.
---

# Hotwire issues

Hotwire catches crashes and turns off the mod that caused them, so the game keeps running. That also means it can hide the real error. In OneClient, restart the launcher to update Hotwire.

## Game hangs, or `ended the world's join part way`

Log line: `[Hotwire] a throw the crash net kept ended the world's join part way, so the world is left`. Hotwire swallowed an exception from another mod, so the real error never shows.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Multiplayer will not connect or the multiplayer screen breaks

Seen as `NoSuchMethodError ... createEntry$cherishedworlds_...` followed by Essential's `lateinit property essentialServerList has not been initialized`, or a crash in Essential's multiplayer screen. Hotwire toggling mods while the game runs can leave another mod half loaded.

Known bug, being fixed. Update Hotwire (OneClient: restart the launcher). If it still happens, open a support ticket with your latest.log so we can track it.

## Hotwire opens by itself over the main menu after a crash

Fixed in PolyPlus 2.7.9. Update (OneClient: restart the launcher).

## Black screen after Hotwire turned off UniversalCraft, or a crash when opening Hotwire

Both are fixed in the Hotwire 0.9.8.3 betas. Update (OneClient: restart the launcher).

## Hotwire turned off a mod

If Hotwire turned off a mod you added such as Bobby (`NullPointerException` in Bobby `Worlds.processMerge`), the bug is in that mod or in a mod it clashes with, not in Hotwire. The Bobby crash (Dynamic Multi World, when several worlds merge) is fixed in Polydium 1.4.47, so update and turn Bobby back on. For other mods, leave it off or update it. See [Known mod conflicts](../oneclient/mod-conflicts.md).

If it turned off a mod OneClient ships, such as wWaypoints, that is a known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Stuck on "Switching mods. One moment."

It can happen when Hotwire has to leave a server to turn a mod on or off. Escape does nothing. PolyPlus replaces Hotwire's screen, so Hotwire can't close it. Restart the game to get out of it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

---
description: Settings that cause behaviour users often report as bugs.
---

# Settings that look like bugs

## Game closes instantly when pressing X in the PolyPlus lobby

The lobby setting **Quit Without Asking** is on. With it on, the X button quits the game with no prompt. Turn it off in the PolyPlus lobby settings to get the confirmation back.

## Flashback recording does nothing

Starting a Flashback recording does nothing and no replay is saved. Flashback is turned off in OneConfig's mod list. Open OneConfig, find Flashback in the mods list and turn it back on.

## Game crashes right away after adding JVM arguments

Some JVM flags only work on newer Java versions. For example, `-XX:+UseCompactObjectHeaders` needs Java 24 or newer, and makes the game crash instantly on Java 21. Remove any custom JVM arguments you added in the instance settings and launch again.

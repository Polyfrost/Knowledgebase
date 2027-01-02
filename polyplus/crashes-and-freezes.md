---
description: PolyPlus crashes, black screens and freezes, and the versions that fix them.
---

# Crashes and freezes

For lobby freezes and startup screens, see also [Lobby and main menu](lobby.md).

## Crash: "Lock is no longer valid"

Error: `Lock is no longer valid`

A PolyPlus bug on 1.21.11.

### Solution

Fixed in PolyPlus. Update (OneClient: restart the launcher).

## Freeze when deleting or moving a server in the server list

The game rewrites the whole server list file while you wait. It is worst on a hard disk with many saved servers. Essential adds to it, because it writes its own backup copy at the same moment.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash when closing the game (macOS)

A native crash in `libEOSSDK-Mac-Shipping.dylib` right after you quit. Your settings are already saved at that point.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash when the pause menu opens (`Index 26, Size 25`)

`IndexOutOfBoundsException` in Fabric's `ButtonList`. It happens when another mod, such as Upgrader, adds a button to the vanilla pause menu after PolyPlus. The game also opens the pause menu when it loses focus.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

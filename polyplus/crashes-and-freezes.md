---
description: PolyPlus crashes, black screens and freezes, and the versions that fix them.
---

# Crashes and freezes

For lobby freezes and startup screens, see also [Lobby and main menu](lobby.md).

## Black screen on launch: `NoClassDefFoundError` UITheme

Error: `NoClassDefFoundError: org/polyfrost/oneconfig/internal/ui/themes/UITheme`

PolyPlus 2.5.3 does not work with OneConfig 1.11.0. A class it uses moved. Seen on 1.21.11.

### Solution

Fixed in PolyPlus 2.6.0. Update (OneClient: restart the launcher).

## Crash: "Lock is no longer valid"

Error: `Lock is no longer valid`

A PolyPlus bug on 1.21.11.

### Solution

Fixed in PolyPlus. Update (OneClient: restart the launcher).

## Freeze of a few seconds about 5 minutes after joining a world (Windows)

A spark profile shows the render thread stuck in a WMI query. PolyPlus 2.5.3 and older checked swap usage through Windows WMI once per launch, on the render thread. That can block for 4 to 5 seconds.

### Solution

Fixed in PolyPlus 2.5.4. Update (OneClient: restart the launcher).

## Crash: `VerifyError` from PolyCompose

See [PolyCompose issues](polycompose.md#crash-verifyerror).

## Freeze when deleting or moving a server in the server list

The game rewrites the whole server list file while you wait. It is worst on a hard disk with many saved servers. Essential adds to it, because it writes its own backup copy at the same moment.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

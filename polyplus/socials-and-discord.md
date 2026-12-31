---
description: Help with PolyPlus socials, friends, party voice, Discord linking and online services.
---

# Socials, party and Discord

## How to link Discord

### Solution

Click your profile icon in the PolyPlus menu, or open the Accounts panel. Press **Link** next to Discord.

## "Couldn't unlink Discord. Check your connection."

Error: `Couldn't unlink Discord. Check your connection.`

This was a bug on the PolyPlus server, not a connection problem. It also made linking Discord to a second account fail with "already linked".

### Solution

Fixed on the server. No mod update needed. Log into the account that has Discord linked, unlink it, then link it on the account you want.

## Socials menu and its keybind missing in a custom or imported instance

The socials menu and its keybind come from Poly+. The instance does not have it.

### Solution

Add Poly+ to the instance from the launcher's mod browser, then relaunch.

## Friends list empty in game

The JVM arguments contain `-Dpolyplus.apiUrl=plus-staging`. This often comes from a copied "beta testing" preset. The launcher re-adds it from the global arguments when the instance arguments are empty.

### Workaround

1. Remove the argument from the instance JVM arguments.
2. Also remove it from the global arguments: launcher settings > Minecraft settings > JVM Arguments.
3. Relaunch.

## Friends do not work on a cracked account

The friend system needs a real (premium) Minecraft account.

### Solution

Use a premium account.

## Party voice cuts out every few minutes

Party voice drops about every 5 minutes, then comes back or stays silent.

### Solution

Known bug, being fixed. The rest of the fix is on the server, so no mod update is needed. Short drops may still happen until it is live.

## Party voice silent and friends cannot join your world (macOS)

Seen with very large mod lists (500+ mods). Voice and world hosting stop working on macOS when the game has more than about 1000 files open. Joining a friend times out, then a screen says "the EOS SDK is shutting down".

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Friends lag in a world you host

**Private Relay** is on by default when you host. It hides your IP address from the players who join, but all traffic goes through a relay server, which can add lag.

A note about this next to the setting is being added. Open a support ticket with the host's latest.log so we can track the lag.

## Change a party member's voice volume

### Solution

In game, open Socials > Party and click the member's card. Use the **Volume** slider (0 to 200%). It is also in the party tab on the main menu. It is not shown for yourself.

## Hide your server address from your party

By default your party sees which server you are on.

### Solution

Turn off **Share My Server With Party** in the PolyPlus party settings (OneConfig mod page).

## Turn off the popup when your party leader switches servers

The popup with a **Join** button shows when your party leader joins another server or hosts a world. The next PolyPlus update adds **Notify When My Leader Switches Servers** to the Party settings. Turn it off to hide the popup. You can still join from the Social menu.

## Others see your OneClient badge with PolyPlus disabled

The server counts an open launcher as a PolyPlus user. Seen on 1.8.9.

### Solution

Known bug, being fixed. Open a support ticket with your `latest.log` so we can track it.

## "Lost connection to PolyPlus. Reconnecting..." toast keeps showing

The toast could show many times in a few minutes. Fixed in PolyPlus 2.7.6: it no longer reconnects every second, and a **Connection Notifications** option hides these toasts. Update (OneClient: restart the launcher).

If PolyPlus features stop working too, check the Polyfrost Discord's status channel for an outage.

## Poly+ sign-in or connection fails

A Poly+ server outage.

### Solution

Wait for the outage to end, and keep PolyPlus updated.

## "Not signed in", skins missing and cannot join servers on 26.3

Error: `Services are unavailable, unable to fetch uri for SESSION/join`, or "authentication servers are currently not reachable" when you join a server.

Minecraft 26.3 could not reach Mojang's service discovery (`discovery.minecraftservices.com`) at launch. This is not a OneClient bug: the vanilla launcher fails the same way.

### Solution

* Restart the game once your network works, or wait up to about an hour for the automatic retry.
* Check your VPN, proxy, antivirus web filtering, DNS and hosts file for `discovery.minecraftservices.com`.
* If it still times out, your router or internet provider may not reach that address. Cloudflare WARP fixed it for one user.
* If vanilla also fails, Mojang is blocking the request on their side.

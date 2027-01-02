---
description: Disconnects, ping spikes and join errors caused by the network or the server, not the client.
---

# Network and server issues

## Glowing outline missing on a server

Your glowing outline shows in singleplayer but not on a server. The server is not sending the glowing effect. This is server side, not a client bug.

## `Connection reset` kicks or huge ping spikes

`Internal Exception: java.net.SocketException: Connection reset`, or ping in the tens of thousands of ms before a disconnect (sometimes with a `DecoderException` about an unknown packet id). The server or the network sends a reset. Other clients and vanilla do the same. If every connection drops at the same second, it is your local network.

### Solution

Nothing to change in the client. Try a wired connection, restart the router and close apps using bandwidth. If it only happens on one server, report it to that server.

## Chunks load slowly and ping spikes

The server is lagging (for example 7 TPS). Chunks come from the server, so the client cannot fix it. Check the server TPS.

## Blocks vanish on right click and can be walked through

Server side. It happens on vanilla too. Report it to the server.

## Network protocol error: registry empty on join

For example registry `zombie_nautilus_variant` is empty. The server runs an older Minecraft version.

### Workaround

Join with a custom instance on the server's own Minecraft version.

## Kicked on join with a `register_custom_items` decode error

The server's Axiom plugin. Remove the Axiom client mod or ask the server.

## Kicked on join with `Invalid custom payload payload!`

Seen on DonutSMP and Minemen on 1.21.11 with both Flashback and Axiom installed. Each mod tells the server about its network channels, and some servers kick you when there are too many.

### Solution

OneClient does not include Flashback or Axiom. Remove one of them to join. A Polydium fix for Flashback's part is being made. With a lot of other mods you can still be over the server's limit after it.

## Kicked with a `map_item_data` decode error

Moonlight Lib changes map packets and needs to be on the server too. Remove it and the mods that need it.

## Kicked for exceeding the packet rate limit

Your log is full of `[voicechat] Connection timeout`. Simple Voice Chat 2.6.x keeps sending packets after a voice timeout until the server kicks you. Long freezes (for example from full RAM) can start the timeout.

Known bug. Fixed in the next Simple Voice Chat update (2.7.0). Restart the launcher once it is out.

## The screen freezes about 10 seconds when a round starts or you switch servers

Your log shows `[Render thread] [voicechat] Connecting to voice chat server`, then nothing for about 11 seconds. Simple Voice Chat 2.6.x looks up the voice server's address while the game waits, so a slow DNS lookup freezes the screen. Seen on 1.21.11.

Known bug. Fixed in the next Simple Voice Chat update (2.7.0). Restart the launcher once it is out. A faster DNS server can also help, see [Windows issues](windows.md#slow-server-join-from-dns).

## Voice chat stops when you connect headphones in game

Simple Voice Chat 2.6.x may not follow a change of audio device. Connect your headphones before you start the game, or restart the game after connecting them.

If it still does not work, open a support ticket with your latest.log.

## Slow server join

See [Windows issues](windows.md#slow-server-join-from-dns).

## Disconnected from PVPHQ with `Failed to decode packet 'clientbound/minecraft:key'`

PVPHQ is using an older snapshot version of Velocity that lets players on Minecraft 26.4 join but sends invalid packets, therefore players get kicked with `Failed to decode packet 'clientbound/minecraft:key'` whenever they are transferred to a different lobby. This is not OneClient's fault, it happens on a vanilla 26.4 client too. PolyPlus lets players on 26.4.1 join 26.4 servers, including PVPHQ, but does not fix server bugs.

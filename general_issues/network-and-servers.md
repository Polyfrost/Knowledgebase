---
description: Disconnects, ping spikes and join errors caused by the network or the server, not the client.
---

# Network and server issues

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

## Kicked for exceeding the packet rate limit

Your log is full of `[voicechat] Connection timeout`. Simple Voice Chat 2.6.x keeps sending packets after a voice timeout until the server kicks you. Long freezes (for example from full RAM) can start the timeout.

### Workaround

Fully restart the game. Disable Simple Voice Chat on strict servers until a fixed release (2.7.0) is out for your version, then update.

## Slow server join

See [Windows issues](windows.md#slow-server-join-from-dns).

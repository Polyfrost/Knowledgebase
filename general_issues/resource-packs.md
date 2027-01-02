---
description: Problems caused by resource packs and server resource packs.
---

# Resource pack issues

To find a bad pack, turn all packs off, then add them back one at a time.

## Loading a resource pack sends you to the title screen (1.21.11)

A toast says `Polytone Late Resource Reload failed`, then you land on the title screen and all packs are turned off. The log shows a `NullPointerException` in Polytone's `FluidPropertiesManager.parseWithLevel`. It happens with any pack.

Fixed in Polydium 1.4.45. Update (OneClient: restart the launcher).

## Armor trims look grey

The BestSaturation pack replaces the trim textures. Disable it or move it below other packs.

## Stuck on the Mojang loading screen with a pack that has core shaders

The log stops after the resource reload. Seen with the Bliss SMP pack on an Intel UHD iGPU with an old driver. The pack ships large core shader overrides that the old driver compiles very slowly or hangs on.

The game can also crash in the Intel driver (`igxelpicd64.dll` or `ig8icd64.dll`) when a server loads such a pack on 1.21.11 with OpenGL. A newer driver did not help in one case.

### Workaround

Find the pack by adding packs back one at a time. For that pack, delete its core shader overlay folder (for example `coreshaders12111`) from the zip. Updating the Intel GPU driver may also help.

## Low FPS and stutter with heavy packs

High resolution and high geometry packs cost far more than the client itself:

* 64x packs (for example Faithful 64x) have 16 times the texture data, plus CTM files.
* Bushy leaves packs draw 30-52 faces per leaf block instead of 6, and again in the shader shadow pass.
* Animated GUI packs (for example Recolourful Containers) upload their textures every tick, even with the GUI closed.
* Packs with many animated textures can cost a lot on integrated GPUs (24% of the render thread in one case).

### Solution

Keep Sodium Video Settings > Performance > **Animate Only Visible Textures** on. When comparing against another client, use the same packs, spot and time of day. If FPS is still low, open a support ticket with your latest.log and a spark profile so we can track it.

## Low FPS near trees with VanillaTweaks leaves (26.4)

Some leaf textures in the pack have nearly invisible pixels where the holes should be. The game then draws those leaves as see-through blocks, which is much slower. One user had 306 FPS with the pack and 577 without it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Running out of video memory with a sky pack (Vulkan)

Nuit loads every sky texture up front, so large sky packs use a lot of VRAM.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Hurt heart flash missing (1.8.9)

Many PvP packs remove the hurt heart sprites or make them look the same as normal hearts. Vanilla shows no flash with them either. Use default hearts or a pack that keeps the hurt sprites.

## Inventory has no background, only outlines (1.8.9)

A "clear inventory" PvP pack. Disable it or use another inventory texture.

## Container GUIs look wrong with a dark GUI pack

An OptiGUI bug with Recolourful Containers DARK. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

Server chests that show the villager trade texture after you right-click a villager NPC are a different OptiGUI bug. Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Text garbled after a server resource pack loads

### Workaround

Press F3+T to reload resources.

## Game freezes and chat is blocked after joining a server

The server sends several resource packs one by one. Each one causes a full resource reload, which is slow with many mods and packs. This is server side.

### Solution

Wait for the reloads to finish, or set Server Resource Packs to Disabled or Prompt in the server entry if you do not need them.

## `Pack 1 failed to download` or server pack download refused

The server's pack URL is broken: it starts with `https:https://`. The server owner needs to fix the resource pack URL in `server.properties`.

## Hypixel resource pack fails with `503`

Hypixel's resource pack server is down. Wait for Hypixel to recover.

## Custom GUI textures missing on one server

Caused by the server's packetevents version. The server needs to update it.

## All resource packs get turned off on Vulkan

A pack's shader uses a word that GLSL reserves, such as `active`, `filter` or `input`, as a name. OpenGL drivers often accept it, Vulkan does not. The reload fails and the game removes every pack.

### Solution

Fixed in Polydium 1.4.47. Update (OneClient: restart the launcher), then turn your packs back on.

## A resource pack will not delete ("Folder In Use")

Windows says the file is open in **OpenJDK Platform binary**. That is Minecraft: the running game can keep pack files open, even for packs that are turned off.

### Solution

Close Minecraft fully, then delete the pack.

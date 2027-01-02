---
description: Settings and intended behaviour in OneClient that users often report as bugs.
---

# Settings that look like bugs

## Game closes instantly when pressing X in the PolyPlus lobby

The lobby setting **Quit Without Asking** is on. With it on, the X button quits the game with no prompt. Turn it off in the PolyPlus lobby settings to get the confirmation back.

## Discord status disappears when you close the launcher

The launcher sets the Discord status, so it has to stay open while you play. To keep it out of the way, set **While Playing** to **Hide while playing** in the launcher settings instead of closing it.

## Discord status does not show the server you play on

An option for this is being added. It will be off by default and only name known public servers.

## Discord status is gone after Discord restarts

It can take up to an hour to come back while the launcher stays open. Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out.

## Discord status never shows (Windows)

Discord is running as administrator, so Windows does not let the launcher connect to it. A stuck Discord process can also block it. The next OneClient launcher update fixes that second case.

### Solution

1. End every Discord process in Task Manager.
2. Open Discord normally, not with **Run as administrator**.

## Flashback recording does nothing

Starting a Flashback recording does nothing and no replay is saved. Flashback is turned off in OneConfig's mod list. Open OneConfig, find Flashback in the mods list and turn it back on.

## Friends list empty in game

A leftover `polyplus.apiUrl` JVM argument points PolyPlus at a test server. Remove it from both the instance and the global JVM arguments. An empty instance JVM argument list is filled from the global one, so check both.

## Settings changed in one instance show up in all instances

This is intended. Instances share one game folder by default, so game settings (`options.txt`) are the same everywhere. To keep separate settings, give the instance its own folder: instance settings > **Game Directory** > Dedicated.

## Resource packs unequipped or lobby layout reset after playing another version

Instances share one game folder by default. Running an older Minecraft version drops resource packs that are too new for it. An older PolyPlus also cannot read a lobby config saved by a newer one, so it resets it (`Failed to load config ID polyplus-lobby.json, marking file as corrupted`).

### Solution

Re-enable the resource packs once. Keep PolyPlus up to date in every instance that shares the folder.

## One instance is much slower than another with the same mods

Video settings differ per game folder. Check render distance, simulation distance, anisotropic filtering, biome blend and cloud range. The launcher does not set these. Copy the options from the fast instance.

## Bundled mods missing in game (motion blur, toggle sprint, etc.)

The mods were unticked during onboarding, or turned off on the Mods page. Open the instance > Mods, search the mod (for example PolyBlur or PolySprint), turn it on, then launch. Turning it on installs it.

## Huge FPS loss with Iris but no shaders

Iris costs FPS even with no shader pack active. Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## Loot beams on dropped items

They come from the Loot Beams mod in the pack. Since PolyPlus 2.7.2 they are off by default. You can turn Loot Beams on or off in the mods list.

Beams that flicker with many items on the ground are a Loot Beams bug. It counts beams wrong at high FPS. Known bug, being fixed.

Do not add **Loot Beams Up**. It lowers FPS a lot, and the pack already has Loot Beams.

## Block or entity info tooltip at the top of the screen

It comes from the Jade mod. Turn off Jade on the instance's Mods page.

## Server list scrolls very slowly on 1.8.9

Smooth Scrolling Refurbished's default **Scroll Strength** of 0.5 is too low. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Mouse feels smoothed or sensitivity feels wrong on 1.8.9

Raw input is on by default. Players used to Badlion or Lunar may feel this as smoothing. If you prefer the old feel, go to **Options > Controls** and click **Raw Input: ON** to turn it off.

## Can't click or pick up items in menus on 1.8.9

Hovering and tooltips work, but clicks in chests and server menus do nothing. Vanilla **Touchscreen Mode** is on. With it on, pressing the mouse doesn't click a slot, and clicking outside the menu closes it. Go to **Options > Controls** and turn **Touchscreen Mode** off.

## Camera feels floaty on macOS with VSync off

On 26.3 on Apple Silicon, VSync off makes Slipstream drop and repeat frames, which looks like mouse smoothing. Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## Borderless fullscreen on macOS covers the menu bar

Intended. Borderless mode fills the whole screen, including the notch area. Use windowed mode if you want to see the menu bar.

## Giant item texture after shrinking the hotbar in the HUD editor

Gnetum's HUD downscaling causes it on some Intel GPUs. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## "Cloud sync is not available right now"

Error: `Cloud sync failed: Cloud sync is unavailable: Cloud sync is not available right now`

Cloud sync is not live yet. Leave it off. Other instance settings work. A launcher update greys the toggle out while the service is off.

## Game process uses about 5 GB in Task Manager

Normal. The default max memory is 4 GB on PCs with 12 GB or more RAM, and Java uses some memory on top of that.

## "Check for updates" says Polydium (or another pack mod) could not be checked

Mods that come with the modpack are updated through the modpack, so the per-mod check skips them. Do not install those mods separately.

## New version card shows the wrong picture

When a new Minecraft version comes out, the launcher keeps old cached art until restart. Fully restart the launcher.

## "BLClient" folders on my PC

These belong to Badlion Client. OneClient does not create them.

## The picture of a modpack is blurred

The launcher blurs the picture of instances that are linked to a modpack. This is intended.

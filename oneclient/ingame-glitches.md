---
description: Graphics corruption, black menus, fullscreen and other in-game glitches in OneClient.
---

# In-game glitches

For the launcher window itself being black, see [Launcher window is black or blank](launcher-black-window.md).

## Shift+P does not open vanilla video settings (26.x, Windows and Linux)

Pressing Shift+P in Video Settings to switch to the vanilla screen does nothing. MacOS Input Fixes 1.16 adds an empty option on systems that are not macOS, and the vanilla screen fails to load.

Fixed in MacOS Input Fixes 1.17. Update (OneClient: restart the launcher).

## Rainbow horizontal lines over the whole screen (26.3, AMD, Vulkan)

Seen on AMD Radeon RX 6000 series GPUs with Vulkan. It is linked to the launcher's force fullscreen option.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Scrambled textures on Vulkan (NVIDIA MX250)

The vanilla Vulkan renderer also scrambles textures on this GPU and driver.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Block highlight missing or plain after picking a style in onboarding

Custom Block Highlight 2.97 changed its config format, and the PolyPlus setup cards still use the old one. The preview shows no highlight, and your colour and width edits are ignored in game. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Block outline draws black with some resource packs

The resource pack changes vanilla's line shader, and Custom Block Highlight's outline used it. Known bug. Fixed in the next Custom Block Highlight update. Restart the launcher once it is out.

## 1.8.9: opening a menu in a world turns the window black or sky blue (AMD)

Seen on older AMD Radeon GPUs (for example RX 560, R7 M340). Pylon 0.3.2 uses a drawing feature that these AMD drivers ignore. A fix is confirmed in a test build. Update when the next Pylon release ships.

## 1.8.9: F11 does not leave fullscreen

F11 does leave fullscreen, but the window comes back at full monitor size with its title bar above the screen, so it looks like nothing changed. Fixed in an upcoming Pylon update. Update when it is released.

## Discord overlay does not show in game

Discord does not see the game started by OneClient as Minecraft. Adding the launcher itself does not help.

### Workaround

While the game runs, open Discord > Settings > Registered Games, add the game process (for example "Minecraft 1.8.9") and turn on the overlay for it. A launcher fix is coming.

## 1.8.9: villages and temples in different places than vanilla for the same seed

Sarcio's `fast_random` option changed the world's random generator. This moves structures such as villages, temples, witch huts and ocean monuments. Terrain is not affected. Fixed in Sarcio 1.2.1, which removes that option. Update (OneClient: restart the launcher).

## Game runs on the integrated GPU on Linux

See [Linux](linux.md).

## Elytra firework boost stops for about a second on servers

The rocket stops boosting for about a second, then picks up again. Fine in singleplayer. Entity Culling's tick culling pauses the attached rocket.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

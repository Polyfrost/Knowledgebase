---
description: Graphics corruption, black menus, fullscreen and other in-game glitches in OneClient.
---

# In-game glitches

For the launcher window itself being black, see [Launcher window is black or blank](launcher-black-window.md).

## Rainbow horizontal lines over the whole screen (26.3, AMD, Vulkan)

Seen on AMD Radeon RX 6000 series GPUs with Vulkan. It is linked to the launcher's force fullscreen option. The exact cause is not known yet.

### Workaround

Turn off **Force fullscreen** in the launcher instance settings. Use F11 in game for fullscreen instead.

## Scrambled textures on Vulkan (NVIDIA MX250)

The vanilla Vulkan renderer also scrambles textures on this GPU and driver, so it is a driver problem, not Polydium.

### Workaround

Set Graphics API to OpenGL.

## Block outline draws black with some resource packs

The resource pack changes vanilla's line shader, and Custom Block Highlight's outline used it. Fixed in an upcoming Custom Block Highlight update. Until then, turn off the resource pack that changes line shaders.

## 1.8.9: opening a menu in a world turns the window black or sky blue (AMD)

Seen on older AMD Radeon GPUs (for example RX 560, R7 M340). Pylon 0.3.2 uses a drawing feature that these AMD drivers ignore. A fix is confirmed in a test build. Update when the next Pylon release ships.

## 1.8.9: F11 does not leave fullscreen

F11 does leave fullscreen, but the window comes back at full monitor size with its title bar above the screen, so it looks like nothing changed. Fixed in an upcoming Pylon update. Update when it is released.

## Discord overlay does not show in game

Discord does not see the game started by OneClient as Minecraft. Adding the launcher itself does not help.

### Workaround

While the game runs, open Discord > Settings > Registered Games, add the game process (for example "Minecraft 1.8.9") and turn on the overlay for it. A launcher fix is coming.

## 1.8.9: villages and temples in different places than vanilla for the same seed

Sarcio's `fast_random` option changed the world's random generator. This moves structures such as villages, temples, witch huts and ocean monuments. Terrain is not affected. Fixed in the next Sarcio release after 1.2.0, which removes that option. Restart the launcher to get the pack update.

## Game runs on the integrated GPU on Linux

See [Linux](linux.md).

---
description: 1.8.9 low FPS, stutter and input lag with Argentum, PolyBlur, Pylon and Sarcio.
---

# 1.8.9 low FPS and stutter

If FPS dropped after a Pylon update, see [1.8.9 fullscreen and window issues](legacy-fullscreen-and-window.md#fps-dropped-after-a-pylon-update).

## Motion blur costs a lot of FPS

PolyBlur's default Hybrid blur ran about 6 full-screen passes every frame on 1.8.9, even when standing still. It hurt most on integrated GPUs.

PolyBlur 2.2.13 needs much less work and skips the motion pass while the camera is still. Update (OneClient: restart the launcher).

Still losing a lot of FPS? Open a support ticket with your latest.log and a spark profile so we can track it.

## Low FPS on older Intel integrated graphics from the HUD (1.8.9)

Polydium's HUD cache redrew the whole screen every frame. On older Intel iGPUs (for example Haswell) that cost more than drawing the HUD normally, most at high resolutions.

### Solution

Improved in Polydium 1.4.46. The cache only redraws the parts of the screen with HUD on them, and turns itself off when it is slower. Update (OneClient: restart the launcher). Still low? Open a support ticket with a spark profile.

## Low FPS on a low-end PC with connected textures on

Cera's **Connected Textures** is on by default. On weak CPUs (for example a dual-core laptop i3) it can cost a lot of FPS.

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## Mouse or camera lags at uncapped FPS on a low-end PC

When the GPU is the limit, Argentum waits for the GPU after reading mouse input, so the camera uses old input. The inventory cursor lags too. Seen on a 2-core laptop with an Intel iGPU.

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## World load stalls while new terrain generates

Singleplayer worlds on 1.8.9 can load slowly where terrain is not generated yet. A Sarcio bug.

Fixed in Sarcio 1.2.2. Update (OneClient: restart the launcher).

## 0 FPS after a server resource pack downloads (1.8.9)

Seen on servers whose pack has many CIT lore rules (for example Hyleria). The game freezes at 0 FPS once the server pack loads. Lunar is fine.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Game freezes near a firework (1.8.9)

A spark profile or thread dump shows `FireworksEntity.tick` and `Level.getCollisions`. In 1.8.9 a firework speeds up every tick until the server removes it. If it is never removed, the game checks more and more blocks until it hangs.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Much lower FPS with High DPI on (macOS, 1.8.9)

High DPI draws many more pixels, and the Vulkan renderer also copied every frame once more than needed.

Polydium 1.6.1 for 1.8.9 skips most of that copying when VSync is off, so High DPI costs less FPS. Update (OneClient: restart the launcher).

## The game freezes the first time you press Tab in a full lobby (1.8.9)

Minecraft 1.8.9 reads every saved player skin from disk at once to draw the heads in the tab list.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

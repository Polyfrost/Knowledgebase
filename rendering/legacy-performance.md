---
description: 1.8.9 low FPS, stutter and input lag with Argentum, PolyBlur, Pylon and Sarcio.
---

# 1.8.9 low FPS and stutter

If FPS dropped after a Pylon update, see [1.8.9 fullscreen and window issues](legacy-fullscreen-and-window.md#fps-dropped-after-a-pylon-update).

## Motion blur costs a lot of FPS

PolyBlur's default Hybrid blur ran about 6 full-screen passes every frame on 1.8.9, even when standing still. It hurts most on integrated GPUs (one Intel iGPU went from 620+ to about 320 FPS).

Known bug. Fixed in the next PolyBlur update. Restart the launcher once it is out.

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

## Input lag and low FPS in lobbies full of maps

Argentum 1.1.0 drew item frame maps one by one.

### Solution

Fixed in Argentum 1.1.1. Update (OneClient: restart the launcher).

## World load freezes for a long time at high view distance

Vanilla loads all chunks at once after a view distance change, and Sarcio dropped terrain it had loaded ahead.

### Solution

Known bug. Fixed in the next Sarcio update. Restart the launcher once it is out.

## World load stalls while new terrain generates

Singleplayer worlds on 1.8.9 can load slowly where terrain is not generated yet. A Sarcio bug. Known bug, being fixed.

## 0 FPS after a server resource pack downloads (1.8.9)

Seen on servers whose pack has many CIT lore rules (for example Hyleria). The game freezes at 0 FPS once the server pack loads. Lunar is fine.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

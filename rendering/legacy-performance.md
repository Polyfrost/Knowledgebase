---
description: 1.8.9 low FPS, stutter and input lag with Argentum, PolyBlur, Pylon and Sarcio.
---

# 1.8.9 low FPS and stutter

If FPS dropped after a Pylon update, see [1.8.9 fullscreen and window issues](legacy-fullscreen-and-window.md#fps-dropped-after-a-pylon-update).

## Motion blur costs a lot of FPS

PolyBlur's default Hybrid blur ran about 6 full-screen passes every frame on 1.8.9, even when standing still. It hurts most on integrated GPUs (one Intel iGPU went from 620+ to about 320 FPS).

### Workaround

Turn off motion blur in PolyBlur. A reworked blur is coming in a PolyBlur update (about +50 FPS in testing).

## Low FPS on a low-end PC with connected textures on

Cera's **Connected Textures** is on by default. On weak CPUs (for example a dual-core laptop i3) it can cost a lot of FPS.

### Workaround

Turn off **Connected Textures** in Cera's settings. A faster connected textures path is in progress.

## Stutter and motion blur tearing with RGSS Texture Filtering

**RGSS Texture Filtering** (off by default) adds a heavy GPU cost on terrain.

### Solution

Turn off **Argentum > RGSS Texture Filtering**.

## Mouse or camera lags at uncapped FPS on a low-end PC

When the GPU is the limit, Argentum waits for the GPU after reading mouse input, so the camera uses old input. The inventory cursor lags too. Seen on a 2-core laptop with an Intel iGPU.

### Workaround

Cap **Max FPS** to 60 in Video Settings. The mouse is smooth when the game is not GPU-bound. A fix in Argentum is in progress.

## Input lag and low FPS in lobbies full of maps

Argentum 1.1.0 drew item frame maps one by one.

### Solution

Fixed in Argentum 1.1.1. Update (OneClient: restart the launcher).

## World load freezes for a long time at high view distance

Vanilla loads all chunks at once after a view distance change, and Sarcio dropped terrain it had loaded ahead.

### Solution

A fix is coming in a Sarcio update. Update when it is out.

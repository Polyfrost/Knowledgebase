---
description: Fixes for low FPS, stutter and memory growth on 1.21.11 and 26.x with Polydium.
---

# Low FPS and stutter (1.21.11 and 26.x)

Start by making sure Polydium is up to date. In OneClient, restart the launcher. Many FPS issues below were fixed in a Polydium release. If FPS is low only in fullscreen, see [Fullscreen, alt-tab and screen capture](modern-fullscreen-and-capture.md). For PolyReflex, see [PolyReflex](polyreflex.md).

## Vulkan FPS lower than other clients

Older Polydium versions had slow Vulkan paths: frame present ran on the render thread, the mailbox present mode limited FPS, and AMD drivers were slow (one user went from 800 to 1300+ FPS after updating).

### Solution

Fixed in Polydium 1.4.24. Update (OneClient: restart the launcher).

## Vulkan much slower than OpenGL on some GPUs

Some GPUs still run worse on Vulkan:

* **AMD RX 7600:** about 600 FPS on Vulkan vs 1500 on OpenGL. Under investigation.
* **Intel Arc B580 (Windows):** about 20 FPS. The Intel Arc Windows Vulkan driver blocks about 45 ms on each frame. Windowed mode does not help. The same PC runs fine on Linux.
* **Weak Intel integrated GPUs:** OpenGL was faster.

### Workaround

Switch to OpenGL: **Video Settings > Graphics API > OpenGL** (turn off "Prefer Vulkan").

## Input feels delayed on Vulkan

Mouse and keyboard feel delayed on Vulkan compared to OpenGL or other clients, mostly when GPU-bound (seen on a GTX 1050). Vulkan frame pacing is still being worked on.

### Workaround

Switch the Graphics API to OpenGL if input feels better there.

## Low FPS or stutter on OpenGL (FenceBatch)

FPS much lower than before (for example 300 to 100), or regular stutter, on OpenGL. Seen on 4-thread CPUs with little RAM, old AMD GPUs on Linux (Mesa radeonsi), and AMD GPUs running OpenGL over D3D12 (where it shows as flickering instead). Polydium's fence batching makes the game wait on the GPU on these setups.

### Workaround

Add this JVM argument in the instance's Java arguments:

```
-Dpolydium.disable=FenceBatch
```

In one case FPS went from about 100 to 220. Switching to Vulkan also removed the stutter on the old AMD GPU.

## Low FPS with Nvidium

Nvidium turns off Sodium's normal terrain path on NVIDIA OpenGL, which skips Polydium's terrain batching. Nvidium does nothing on Vulkan.

### Solution

Remove Nvidium and set the Graphics API to Vulkan. FPS went up about 80% in one case.

## FPS drops with PolyBlur motion blur or ColorSaturation

PolyBlur motion blur (Hybrid mode) and ColorSaturation each add full-screen GPU passes every frame, even when idle. One NVIDIA laptop went from 318 to 464 FPS with both off.

### Workaround

Turn off PolyBlur motion blur and ColorSaturation if FPS matters more to you. A PolyBlur fix for the idle cost is in progress.

## 10 to 40 FPS with the Waypoints mod (26.3)

The wWaypoints mod checks every player every tick.

### Solution

Update Polydium. It now patches the wWaypoints lag.

## Big FPS drop after pressing R (Iris shader reload)

Reloading Iris shaders with no shader pack active made every chunk rebuild over and over.

### Solution

Fixed in a Polydium update after 1.4.23. Update (OneClient: restart the launcher). On older versions, restart the game after an accidental reload.

## FPS slowly drops in a world (Vulkan)

FPS drops over time (for example 80 to 30). Seen on 26.3 Vulkan with an AMD iGPU. Cause unknown.

### Workaround

Change the render distance to any value, then back. FPS comes back right away.

## Freezes when turning and about 3 FPS after adding Sodium

Polydium got removed by accident while adding Sodium, so the game ran on plain OpenGL without it.

### Solution

Reinstall Polydium and use the Vulkan backend.

## Memory use grows by several GB over a session

Polydium's draw buffer grew to peak demand (up to 1 GB) and never shrank. Mods like Gnetum make this worse. Seen mostly on 8 GB Macs.

### Solution

Fixed in Polydium 1.4.34. Update (OneClient: restart the launcher).

## Low FPS on an Intel Mac with a Retina or 4K display (26.3)

26.3 renders at full Retina pixel density, which is too heavy for the GPU.

### Solution

**Options > Video Settings > Sodium Extra > Extras**, tick **Reduce Resolution on macOS**, click Apply and restart the game. One user went from 90 to 320+ FPS.

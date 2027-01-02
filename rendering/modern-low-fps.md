---
description: Fixes for low FPS and stutter on 1.21.11 and 26.x with Polydium.
---

# Low FPS and stutter (1.21.11 and 26.x)

Start by making sure Polydium is up to date. In OneClient, restart the launcher. Many FPS issues below were fixed in a Polydium release. If FPS is low only in fullscreen, see [Fullscreen, alt-tab and screen capture](modern-fullscreen-and-capture.md). For PolyReflex, see [PolyReflex](polyreflex.md).

## Vulkan much slower than OpenGL on some GPUs

Some GPUs still run worse on Vulkan:

* **AMD RX 7600:** about 600 FPS on Vulkan vs 1500 on OpenGL. Under investigation.
* **Intel Arc B580 (Windows):** about 20 FPS. The Intel Arc Windows Vulkan driver blocks about 45 ms on each frame. Windowed mode does not help. The same PC runs fine on Linux.
* **Weak Intel integrated GPUs:** OpenGL was faster.

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## Input feels delayed on Vulkan

Mouse and keyboard feel delayed on Vulkan compared to OpenGL or other clients, mostly when GPU-bound (seen on a GTX 1050). Vulkan frame pacing is still being worked on.

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## Low FPS or stutter on OpenGL (FenceBatch)

FPS much lower than before (for example 300 to 100), or regular stutter, on OpenGL. Seen on 4-thread CPUs with little RAM, old AMD GPUs on Linux (Mesa radeonsi), and AMD GPUs running OpenGL over D3D12 (where it shows as flickering instead). Polydium's fence batching makes the game wait on the GPU on these setups. It can also show as FPS drops near other players.

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## Low FPS with Nvidium

Nvidium turns off Sodium's normal terrain path on NVIDIA OpenGL, which skips Polydium's terrain batching. Nvidium does nothing on Vulkan.

Known incompatibility, being looked at. Open a support ticket with your latest.log and a spark profile so we can track it.

## FPS drops with PolyBlur motion blur or ColorSaturation

PolyBlur motion blur (Hybrid mode) and ColorSaturation each add full-screen GPU passes every frame, even when idle. One NVIDIA laptop went from 318 to 464 FPS with both off. Since PolyBlur 2.2.13, the motion pass is skipped while the camera is still.

ColorSaturation 1.3.7 needs one pass less on 1.8.9. Update (OneClient: restart the launcher).

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## FPS slowly drops in a world (Vulkan)

FPS drops over time (for example 80 to 30). Seen on 26.3 Vulkan with an AMD iGPU. Cause unknown.

### Workaround

Change the render distance to any value, then back. FPS comes back right away.

## Freezes when turning and about 3 FPS after adding Sodium

Polydium got removed by accident while adding Sodium, so the game ran on plain OpenGL without it.

### Solution

Reinstall Polydium and use the Vulkan backend.

## Low FPS near many dropped items or other moving models (Vulkan)

FPS can fall from about 240 to 30-50. Polydium sent the model data to the graphics card in a slow way.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile.

## FPS stays below the FPS limit

With an FPS limit set, the game lands below it, for example 210 at a 240 limit, while uncapped FPS is much higher.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Low FPS with Iris shaders on Vulkan (1.21.11)

Iris shader packs on Vulkan on 1.21.11 run slower than they should.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Very low FPS on Vulkan without a supported GPU (1.21.11 to 26.3)

If no GPU on the PC supports Polydium's Vulkan, the game could run Vulkan on the CPU instead.

Fixed in Polydium 1.5.3: the game now uses OpenGL in that case. Update (OneClient: restart the launcher).

## Lower FPS with Sodium 0.8.15 (1.21.1)

Older Polydium versions turned off their Sodium optimizations, because they did not know this Sodium version.

Fixed in Polydium 1.5.3. Update (OneClient: restart the launcher).

## Low FPS on OpenGL on 26.4.1

Minecraft 26.4.1 always sends debug markers to the graphics driver, which can cost a lot of FPS. In one case a fix took FPS from 30 to over 100 on an RX 570.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## `Polydium's Sodium optimizations are off` in the log (1.21.11)

Polydium's Sodium optimizations need Sodium 0.8.14 or 0.8.15 on 1.21.11. Voxy 0.2.16-beta only works with Sodium 0.8.12, so packs with that Voxy version lose them. Support for 0.8.12 is being worked on.

## Low FPS near many mobs with Fresh Animations (1.21.1)

Entity Model Features 3.3.17 cannot use its fast drawing path with Sodium 0.8.14 and 0.8.15. The log says `Custom model support for Sodium vertex writing unavailable`.

Known bug. Fixed in the next Entity Model Features update. Restart the launcher once it is out.

## Slow text, items and mobs with Iris or Particle Core (1.21.1)

These mods turned off Polydium's faster drawing. Fixed in Polydium 1.5.4. Update (OneClient: restart the launcher).

## Lower FPS near mobs after you turn on a resource pack (26.2 and newer)

This can happen with a pack that replaces the entity shader. Polydium's faster mob drawing then stays off until you restart the game, even if you remove the pack. The log says `missing output at location 9`.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## FPS starts low and climbs for minutes (Vulkan, 1.21.11)

Seen on Intel Iris Xe, where VulkanMod reached a high FPS sooner.

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## Short freeze when you switch worlds or servers (OpenGL, 1.21.1 to 26.1)

Sodium builds its terrain shaders again on every world switch. On an Intel HD 530 this took about half a second each time.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

---
description: What PolyReflex does, and fixes for crashes and FPS loss with it.
---

# PolyReflex

PolyReflex lowers input latency. It uses NVIDIA Reflex or AMD Anti-Lag 2 when the GPU supports it, and a software fallback otherwise. It is an opt-in mod in the Performance bundle and only works on Vulkan.

## What is PolyReflex, do I need it?

It is optional and not needed for normal play. It reduces input delay. It is not an FPS mod, so it will not raise your FPS. Judge it by how responsive input feels.

On older GPUs without Reflex or Anti-Lag 2 (for example older AMD Radeon cards), PolyReflex uses the software fallback and will not break the game.

## Low FPS, bad 1% lows or spikes with PolyReflex on

Seen on Intel and AMD integrated GPUs and older NVIDIA cards (for example GT 730), which have no Reflex or Anti-Lag 2. The software fallback waits for the GPU to go idle every frame, so CPU and GPU never overlap. FPS can drop a lot (for example 300 to 130 on an Intel iGPU), and any CPU hitch adds straight to frame time.

Fixed in PolyReflex 0.2.4. Update (OneClient: restart the launcher). Remove any PolyReflex jar you added by hand so the bundled one loads.

## PolyReflex says it needs a newer Polydium

`polyreflex 0.2.3 requires polydium >=1.4.33`, or PolyReflex will not load.

An older Polydium is loaded. Usually an old Polydium jar was added by hand, the bundled Polydium was switched off in the launcher, or the launcher had not finished updating Polydium.

### Solution

1. Delete any Polydium jar you added by hand.
2. Turn the bundled Polydium back on in the instance's mod list.
3. Use **Check for Updates** in OneClient so Polydium is 1.4.33 or newer.

If it still fails, open a support ticket with the newest launcher log.

## Don't use a third-party "Reflex" mod with PolyReflex

Third-party reflex mods (for example "Reflex AntiLag") hook the same frame timing as PolyReflex. Remove the third-party mod and keep PolyReflex.

## Keyframe exports are slow with PolyReflex (NVIDIA)

NVIDIA Reflex also paces and caps the frames of an export.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The FPS limit is applied twice (1.21.11)

With Reflex or Anti-Lag 2 on, Minecraft's own FPS limiter still runs on top of the driver's limit.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## No FPS limit on the "Saving world" screen (26.1 and newer)

With Reflex or Anti-Lag 2 on, the game ignores your FPS limit while it saves a singleplayer world.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

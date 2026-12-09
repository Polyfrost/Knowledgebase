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

### Workaround

A fix is coming in the PolyReflex release after 0.2.3. Until then, do one of these:

* Turn PolyReflex off in the mods list.
* Add the JVM argument `-Dpolyreflex.off=true`.
* On weak integrated GPUs, switch the Graphics API to OpenGL. It was faster there.

When the fix ships, remove any PolyReflex jar you added by hand so the bundled one loads.

## Crash on startup with Polydium (Vulkan)

`Mixin transformation of org.polyfrost.polydium.vulkan.VulkanQueue$Submission failed`

or

`VulkanQueueSubmissionMixin ... (0/1) succeeded. Scanned 0 target(s)`

Polydium 1.4.24 changed how it submits Vulkan work. PolyReflex 0.2.1 still hooks the old method.

### Solution

Update PolyReflex to 0.2.3 or newer and Polydium to 1.4.33 or newer (OneClient: restart the launcher). Also remove the third-party "Reflex AntiLag" mod if installed.

## PolyReflex says it needs a newer Polydium

`polyreflex 0.2.3 requires polydium >=1.4.33`, or PolyReflex will not load.

An older Polydium is loaded. Usually an old Polydium jar was added by hand, the bundled Polydium was switched off in the launcher, or the launcher had not finished updating Polydium.

### Solution

1. Delete any Polydium jar you added by hand.
2. Turn the bundled Polydium back on in the instance's mod list.
3. Use **Check for Updates** in OneClient so Polydium is 1.4.33 or newer.

If it still fails, turn PolyReflex off and send the newest launcher log.

## Don't use a third-party "Reflex" mod with PolyReflex

Third-party reflex mods (for example "Reflex AntiLag") hook the same frame timing as PolyReflex. Remove the third-party mod and keep PolyReflex.

---
description: Fullscreen FPS drops, alt-tab problems, and Discord, OBS or Medal capture issues on 1.21.11 and 26.x with Polydium.
---

# Fullscreen, alt-tab and screen capture (1.21.11 and 26.x)

Fullscreen modes are set in **Video Settings > Fullscreen Mode** (Cubes Without Borders). The options that matter here:

* **Borderless:** fast. On Windows the GPU driver may send the game straight to the screen, which skips the Windows compositor.
* **Capture-Friendly Borderless:** a Polydium option in Video Settings (off by default). Use it with Borderless so capture apps see the live game.
* **Compatibility Borderless:** Windows composes the window. Capture always works but FPS is lower.
* **Exclusive:** minimizes the game when you alt-tab.

For 1.8.9, see [1.8.9 fullscreen and window issues](legacy-fullscreen-and-window.md).

## Discord stream, Medal or OBS shows a frozen, black or choppy game

The game looks fine on your screen, but Discord screen share is choppy or frozen, Medal records black, or FPS drops near zero while sharing. Mostly NVIDIA on Vulkan.

In borderless fullscreen the NVIDIA driver can flip the game straight to the screen, which bypasses the Windows capture these apps use.

### Solution

1. Remove any Polydium test jar you added by hand.
2. Set **Fullscreen Mode** to **Borderless**.
3. Turn on **Capture-Friendly Borderless** in Video Settings (also in OneConfig).
4. Restart the game.

Other options:

* NVIDIA Control Panel > **Vulkan/OpenGL present method** = **Prefer layered on DXGI swapchain** (setting it to **Auto** also helped one user).

Experimental Borderless can freeze Discord streams.

## FPS drops more and more over time with Medal

FPS falls over a session and GPU memory used by `javaw` keeps climbing (seen up to about 26 GB) while Medal is running. Lunar drops the same way with Medal open. Medal's game capture hook causes it.

### Solution

In Medal, turn on advanced window capture, or close Medal fully while playing.

## OBS game capture does not hook the game (Intel iGPU, Vulkan)

OBS Vulkan capture needs shared-texture support that some Intel drivers do not have.

### Workaround

Use OBS **Window Capture** instead. Updating the Intel driver may also help.

## Snipping Tool (Win+Shift+S) shows an old frame (AMD)

The AMD driver takes the fullscreen window into direct flip mode, so Windows stops composing it. Screen capture then shows the last composed frame, often from before your last alt-tab. Happens on Vulkan and OpenGL.

### Workaround

* Vulkan: use Borderless and turn on **Capture-Friendly Borderless**.
* OpenGL: set Fullscreen Mode to **Compatibility Borderless**.

Both cost FPS (about 20% on an AMD iGPU), so only use them if you need live screenshots or recording. Alt-tabbing once also makes capture work again until the next fullscreen switch.

## Big FPS drop in fullscreen on NVIDIA, windowed is fine

For example 3000+ FPS windowed but 200 to 300 in fullscreen. Seen on RTX cards, often with high refresh or G-SYNC monitors. It also happens in vanilla. Alt-tab can briefly restore FPS.

The NVIDIA Control Panel forces vsync on the fullscreen path, so frames are paced by the monitor.

### Solution

1. NVIDIA Control Panel > **Manage 3D settings**: set **Vertical sync** to **Off**, both in Global and in any javaw or Minecraft program profile. Check **Max Frame Rate** is off too. Driver updates can reset these.
2. If it still drops, set Fullscreen Mode to **Borderless** and turn on **Capture-Friendly Borderless**.
3. On Optimus laptops where that still drops, open a support ticket with your latest.log and a spark profile so we can track it.

## Low FPS in borderless fullscreen

Normal borderless is composed by Windows, which costs FPS.

### Solution

Turn on Polydium **Experimental Borderless** (OneConfig > Performance > Polydium). It disables G-Sync and FreeSync, and can freeze Discord streams.

## Low FPS in Compatibility Borderless

Compatibility Borderless makes Windows compose the window, which lowers and caps FPS (a laptop dropped from about 3600 to 200 FPS). Use normal **Borderless** or fullscreen if you don't need capture apps to see the live game.

## Game minimizes when you alt-tab

Fullscreen Mode is set to **Exclusive**, which minimizes on alt-tab. Set **Video Settings > Fullscreen Mode** to **Borderless**.

## Screen frozen after alt-tab in exclusive fullscreen (AMD, Vulkan)

When the game minimizes in exclusive fullscreen, the AMD driver keeps showing the last game frame.

Fixed in Polydium 1.4.43. Update (OneClient: restart the launcher).

## Whole PC freezes in a world, Win key and alt-tab dead (AMD, Vulkan)

Seen on an AMD Radeon iGPU. The log ends right after "Saving and pausing game". Likely the Vulkan fullscreen swapchain keeps control of the screen after focus is lost.

### Workaround

Temporary, until the fix ships: switch the Graphics API to OpenGL. Open a support ticket with your latest.log so we can track it.

## Freeze on F11 or alt-tab (Vulkan, 26.3)

The game freezes when you press F11 or alt-tab out while on Vulkan.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Recording is scrambled (OpenGL)

Some game capture software records a scrambled picture on OpenGL while the game itself looks fine. Seen on 1.21.11 and newer.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Fullscreen Resolution goes back to an old value after a restart

The bundled Remember My Txt writes the old resolution and refresh rate back to `options.txt` after you pick **Current**.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher). Then set Fullscreen Resolution to **Current** once more and restart the game.

## Fullscreen is blurry on macOS (1.21.1 to 26.2)

On some Retina displays, fullscreen switches the screen to a low resolution. Tabbing out is also slow. 26.3 and newer do not have this problem.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Lower FPS with Early Swapchain Acquire (Vulkan)

With VSync off, the game can wait for a free frame before it starts the next one. Seen most on AMD integrated graphics.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

---
description: 1.8.9 fullscreen, borderless, alt-tab and window problems with Argentum and Pylon.
---

# 1.8.9 fullscreen and window issues

On 1.8.9, Argentum and Pylon handle the game window. The fullscreen mode is set in **Video Settings > Fullscreen Mode** or **OneConfig > Argentum > General > Fullscreen Mode**. **Borderless** is the default.

For crashes when entering fullscreen, see [1.8.9 crashes](legacy-crashes.md).

## Alt-tab goes black, "Borderless" acts like exclusive fullscreen (NVIDIA)

Since Argentum 1.1.1, Borderless makes the window exactly the size of the monitor. NVIDIA's OpenGL driver treats that like exclusive fullscreen, so alt-tab goes black.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Black flash when tabbing between two monitors

**Experimental Borderless** uses a window the exact size of the monitor, which Windows treats like exclusive fullscreen.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Picture offset, desktop visible at the top left

After going borderless, the window sometimes keeps its old windowed position. This likely happens when Windows marks the window as not responding during a long load.

### Workaround

Press F11 twice. Avoid clicking the window while the game is still loading.

## F11 back to windowed gives a window with no title bar

Pylon restores the window at monitor size at the top left, so the title bar is off-screen.

### Solution

A fix is coming in the Pylon release after 0.3.2. Update when it is out.

## Fullscreen keeps the title bar or wrong size with Essential

Pylon ignores Essential's **Windowed Fullscreen** handling, so the window keeps its title bar or goes back to the old size after F11.

Fixed in ForgeCompat 1.1.12. Update (OneClient: restart the launcher).

## Hazy or washed-out picture, screenshots look fine

Seen on Windows 11 with the Windhawk mod "Translucent Windows". It makes Windows use the game window's alpha channel, so the desktop shows through. F11 does not help.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## FPS dropped after a Pylon update

FPS roughly halved, or lower than OptiFine. Seen on NVIDIA Optimus laptops and AMD GPUs. Pylon 0.3.1 and 0.3.2 fill the window alpha channel every frame, which costs a lot on some setups.

### Solution

Pylon 0.3.3 only uses window alpha when needed. Update (OneClient: restart the launcher). Still low? Open a support ticket with your latest.log and a spark profile.

## External CPS limiter does nothing in game (1.8.9, Windows)

A separate CPS limiter program works in the inventory but not while playing. Pylon reads mouse buttons directly from the mouse, so the program cannot block them.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## The game does not close while it is loading (1.8.9)

The X button and Alt+F4 do nothing until loading is done.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

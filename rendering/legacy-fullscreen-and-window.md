---
description: 1.8.9 fullscreen, borderless, alt-tab and window problems with Argentum and Pylon.
---

# 1.8.9 fullscreen and window issues

On 1.8.9, Argentum and Pylon handle the game window. The fullscreen mode is set in **Video Settings > Fullscreen Mode** or **OneConfig > Argentum > General > Fullscreen Mode**. Since Argentum 1.1.1, **Borderless** is the default.

For crashes when entering fullscreen, see [1.8.9 crashes](legacy-crashes.md).

## Crashes or hangs with NVIDIA ShadowPlay

Argentum 1.1.0's default "overhanging" borderless mode breaks ShadowPlay capture.

### Solution

Update Argentum to 1.1.1 or newer (OneClient: restart the launcher). Borderless is the default there. On 1.1.0, switch the fullscreen mode to **Experimental Borderless**.

## Alt-tab goes black, "Borderless" acts like exclusive fullscreen (NVIDIA)

Since Argentum 1.1.1, Borderless makes the window exactly the size of the monitor. NVIDIA's OpenGL driver treats that like exclusive fullscreen, so alt-tab goes black.

### Workaround

Set **OneConfig > Argentum > General > Fullscreen Mode** to **Compatibility Borderless**, then press F11 twice.

## Black flash when tabbing between two monitors

**Experimental Borderless** uses a window the exact size of the monitor, which Windows treats like exclusive fullscreen.

### Workaround

Use the normal **Borderless** mode instead of Experimental Borderless.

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

### Workaround

Turn off **Windowed Fullscreen** in the Essential settings until a Pylon update fixes it.

## Hazy or washed-out picture, screenshots look fine

Seen on Windows 11 with the Windhawk mod "Translucent Windows". It makes Windows use the game window's alpha channel, so the desktop shows through. F11 does not help.

### Workaround

Exclude `javaw.exe` from Windhawk's "Translucent Windows" mod, or turn that mod off. A Pylon fix is in progress.

## FPS dropped after a Pylon update

FPS roughly halved, or lower than OptiFine. Seen on NVIDIA Optimus laptops and AMD GPUs. Pylon 0.3.1 and 0.3.2 fill the window alpha channel every frame, which costs a lot on some setups.

### Solution

A fix is coming in the Pylon release after 0.3.2. It only uses window alpha when needed. Update when it is out.

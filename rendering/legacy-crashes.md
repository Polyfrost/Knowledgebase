---
description: 1.8.9 crashes involving Argentum, Pylon and their conflicts.
---

# 1.8.9 crashes

## Crash when entering fullscreen: `0xc0000409`

The game crashes at launch or when entering fullscreen with exit code `0xc0000409` (faulting module `nvoglv64.dll`). Seen on Windows with NVIDIA GPUs.

Argentum 1.1.0's default "overhanging" fullscreen mode crashes the NVIDIA OpenGL driver.

### Solution

Fixed in Argentum 1.1.1. Borderless is the default there. Update (OneClient: restart the launcher).

## Crash on every launch with Exclusive fullscreen

Exclusive fullscreen fails on some setups (seen on an NVIDIA RTX laptop). Cause not pinned yet.

### Workaround

Temporary, until the fix ships: set the fullscreen mode back to **Borderless** in Video Settings. Open a support ticket with your latest.log so we can track it.

## Argentum glint or instancing crash: `uItemGlintMatrix1`

A native crash `0xc0000409`, or `NullPointerException` for uniform `uItemGlintMatrix1` in `InstanceShader` ("entity instancing disabled"). Enchant glint may look broken.

Argentum expected shader values that the driver had optimized out.

### Solution

Fixed in Argentum 1.1.2. Update (OneClient: restart the launcher).

## Crash: `Mixin transformation of org.lwjgl.input.Keyboard failed`

`Mixin transformation of org.lwjgl.input.Keyboard failed` (`Mixin_HostKeyboard polycompose$skipConsumed`), or another startup crash with Pylon.

legacy-lwjgl3 and Pylon both ship the same classes. They cannot be installed together.

### Solution

Remove legacy-lwjgl3. Pylon replaces it.

## Crashes or hangs with NVIDIA ShadowPlay

See [1.8.9 fullscreen and window issues](legacy-fullscreen-and-window.md).

## Crash in `ig7icd64.dll` (Intel HD 2500 and similar)

`EXCEPTION_ACCESS_VIOLATION` in `ig7icd64.dll` soon after launch or when joining a world. Old Intel drivers crash on a terrain shader in Argentum 1.3.1.

### Solution

Known bug, being fixed. Open a support ticket with the `hs_err_pid` file from the game folder.

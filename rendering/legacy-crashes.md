---
description: 1.8.9 crashes involving Argentum, Pylon and their conflicts.
---

# 1.8.9 crashes

## Crash on every launch with Exclusive fullscreen

Exclusive fullscreen fails on some setups (seen on an NVIDIA RTX laptop). Cause not pinned yet.

### Workaround

Temporary, until the fix ships: set the fullscreen mode back to **Borderless** in Video Settings. Open a support ticket with your latest.log so we can track it.

## Crash: `Mixin transformation of org.lwjgl.input.Keyboard failed`

`Mixin transformation of org.lwjgl.input.Keyboard failed` (`Mixin_HostKeyboard polycompose$skipConsumed`), or another startup crash with Pylon.

legacy-lwjgl3 and Pylon both ship the same classes. They cannot be installed together.

### Solution

Remove legacy-lwjgl3. Pylon replaces it.

## Crash in `ig7icd64.dll` (Intel HD 2500 and similar)

`EXCEPTION_ACCESS_VIOLATION` in `ig7icd64.dll` soon after launch or when joining a world. Old Intel drivers crash on a terrain shader in Argentum 1.3.1 to 1.3.3.

### Solution

Known bug, being fixed. Open a support ticket with the `hs_err_pid` file from the game folder.

## Crash on Intel HD 3000 (`ig4icd64.dll`)

`EXCEPTION_ACCESS_VIOLATION` when the first terrain is drawn in a world. The Intel driver gives Argentum a bad memory address.

### Solution

Known bug, being fixed. Open a support ticket with the `hs_err_pid` file from the game folder.

## Crash with Bliss shaders on macOS

The game closes with a `SIGSEGV` in `AppleMetalOpenGLRenderer` (`setTexturesAndSamplersInternal`) when a world loads. Bliss uses more texture slots than the Mac's OpenGL driver handles in old-style shaders. Other packs that use as many can crash the same way.

Known bug, being fixed. Open a support ticket with your latest.log and the `hs_err_pid` file from the game folder.

## Crash with Afterglow on Vulkan (1.8.9)

The crash report shows a `NullPointerException` at `Checks.check` under `glBlitNamedFramebuffer`. Other mods that use newer OpenGL functions can crash the same way.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Game freezes when switching lobbies or worlds near player heads (1.8.9)

The game hangs for good during the switch. Windows can show exit code `0xcfffffff`. Legacy Skin Layers and the chunk loading wait for each other.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash when joining a singleplayer world (1.8.9)

`NullPointerException` at `Channel.flush()` because the network channel is still null. It happens rarely, when the game ticks before the connection is ready. A Sarcio bug.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The game stops at startup on Lunar Client with Polydium (1.8.9)

Polydium 1.5.0 does not support Lunar Client and says so in a message. Use OneClient instead.

---
description: Crashes and freezes caused by GPU drivers, CPUs, Java builds or Windows memory settings.
---

# Driver, hardware and Java crashes

If the crash also happens in vanilla or in other launchers, it is usually one of these.

## Random native crashes on Intel 13th or 14th gen CPUs

Native `EXCEPTION_ACCESS_VIOLATION` crashes, or `jvm.dll` crashes at a different offset each time, often after long sessions. Other launchers crash too. These CPUs have a known instability problem.

### Solution

Update the BIOS and CPU microcode. If it still crashes, contact Intel for a warranty replacement.

## 1.8.9 crashes on launch in `nvoglv64.dll`

Event Viewer shows a `javaw.exe` fault in `nvoglv64.dll` with code `0xc0000409`, after an NVIDIA driver update. The driver install is broken.

### Solution

Clean reinstall the NVIDIA driver (custom install > clean install, or use DDU).

## Game hard freezes with no crash report

The log just stops. Usually a GPU driver hang.

### Solution

Clean reinstall the GPU driver.

## Crash in `atio6axx.dll`

Old AMD graphics driver.

### Solution

Update the AMD driver.

## `GLFW error 65543: WGL: WGL_ARB_create_context_profile is unavailable`

The GPU the window uses has no real OpenGL driver (missing, or the generic Microsoft display driver). Common on laptops.

### Solution

Install or update the GPU driver from the laptop maker's or GPU vendor's site.

## `VK_ERROR_DEVICE_LOST`

Seen with a GPU overclock (for example MSI Dragon Center "Extreme Performance").

### Solution

Set the GPU overclock back to 0.

## Screen goes black and flickers, `LiveKernelEvent 117`

Seen on Windows on ARM laptops (Snapdragon X Elite, Adreno GPU). The GPU driver times out and resets. It also happens outside Minecraft under GPU load.

### Solution

Update the GPU driver through the laptop maker's tool (for example Lenovo Vantage). If a new driver adds glitches only in the game window, roll back and report it.

## NVIDIA Control Panel settings will not change

The NVIDIA profile database is corrupt.

### Workaround

1. Close the NVIDIA Control Panel.
2. Go to `C:\ProgramData\NVIDIA Corporation\Drs`.
3. Rename `nvdrsdb0.bin` and `nvdrsdb1.bin` so they end in `.bak`.
4. Restart the PC.

## JVM crash in `g1HeapRegionManager.cpp:55` or other G1 errors (Java 25)

Older Microsoft builds of OpenJDK 25 (25.0.1, 25.0.2), and the Mojang runtime built on them, have G1 garbage collector bugs. Fixed in 25.0.5.

### Solution

Update Java to 25.0.5 or newer, or use Adoptium (Temurin) 25. OneClient replaces broken Java 25 builds automatically.

## `paging file is too small`

Windows hit its memory commit limit.

### Solution

Increase the Windows page file size or close other apps. Windows refuses a larger page file if the drive does not have enough free space, so free up space first.

If the crash log shows that Windows ran out of memory while the game itself uses little, check Discord. On one PC with an old graphics card, Discord's **Clips** feature filled the memory within a minute. Turning off Clips in Discord's settings stopped the crash.

## Is my access token in the crash log?

`hs_err` and crash logs can contain the `--accessToken` launch argument. [mclo.gs](https://mclo.gs) hides the access token automatically when you upload a log there.

## Vulkan uses the integrated GPU, NVIDIA GPU not found

The log shows no NVIDIA GPU in the Vulkan device list, so the game runs on the integrated GPU. The NVIDIA driver install is broken and does not register its Vulkan driver.

### Solution

Do a clean reinstall of the NVIDIA driver from NVIDIA's site.

## Random crashes after adding or changing RAM

Bad RAM crashes the game in different places, such as `jvm.dll`, and often not in the same spot twice. Test it with MemTest86. If it finds errors, test one stick at a time and stop using the bad one.

## Crash at startup: `GLFW error before init`

Seen on 1.21.11. A mod asked for a key name before the game window was ready. OneConfig can do this when PolyPlus moves an old keybind, and other mods can cause it too.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

---
description: macOS-specific issues, mostly blank windows and mods that misbehave on Apple Silicon.
---

# macOS issues

## Window is blank, navy, light blue or black, or menus are invisible (macOS older than 15.4)

The log shows `[gla] running pass-through because: gla does not support AppleMetalOpenGLRenderer`, or the game runs fine but nothing is drawn. On 1.8.9 the menus and GUI are invisible. The gla mod does not support the OpenGL renderer on macOS below 15.4. Navy is the OneClient lobby sky colour, so only the background clears reach the screen.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it. macOS 15.4 or newer is not affected.

## Magenta or pink title screen with Vulkan

Essential (seen with 1.5.2) does not render on the Vulkan backend on macOS (MoltenVK). Known incompatibility, being looked at.

Remove Essential to play, and open a support ticket with your latest.log so we can add compat.

## Black strip at the top of the screen in borderless fullscreen

On MacBooks with a camera notch, Cubes Without Borders "Borderless" places the window below the notch on purpose. The hidden menu bar leaves that row black. This is normal. Use Windowed or Exclusive mode if you want the full screen.

## Black window with Skyblocker (Apple Silicon, OpenGL, 26.2)

The log repeats `GL_INVALID_OPERATION in a GL call`. Skyblocker 6.11.0 has a Mac workaround that stops buffers from updating.

Fixed in Skyblocker 6.12.0. Update (OneClient: restart the launcher).

## Voxy freezes the game when joining a world (Apple Silicon)

Log shows `librocksdbjni-osx-arm64.jnilib was not found inside JAR`, then a black screen or beachball. The Modrinth Voxy build (0.2.20-beta) leaves out the macOS storage library, and a Voxy bug then hangs the game instead of crashing.

### Solution

Remove Voxy on Apple Silicon Macs until Voxy ships macOS natives. `GL_INVALID_VALUE` / `gldCopyBufferSubData` warnings in the log are harmless.

## Flashback replay editor is black

Slipstream presents frames itself, so Flashback's editor UI drawn after that never shows.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## `NoSuchMethodError` or `Ticking Particle` crash (QuickDraw)

The QuickDraw mod caches transformed classes between launches and breaks mixin names (`...$polydium_$md$...`, `...$fabric-particles-v1_$md$...`). Remove QuickDraw and relaunch.

## MacOS Input Fixes reported as incompatible

Fabric Loader wrongly reports MacOS Input Fixes as incompatible. This is a known Fabric Loader bug. Ignore it.

## Big FPS drop with the inventory or chat open (Blur+)

Blur+ blurs the whole screen behind in-game menus, which is costly at high Mac resolutions. Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## The game does not start on macOS 10.14 or 10.15

Newer Java builds are made for macOS 11 and cannot open a window on these versions. On 10.14 the game's sound library fails too.

Known bug, being fixed. Open a support ticket with your launcher log.

## No full screen button in the OneClient launcher

The launcher hides the normal macOS window buttons, and its own button only makes the window bigger. A **View** menu with full screen is being added.

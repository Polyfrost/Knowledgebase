---
description: Windows features and apps that break or confuse the game.
---

# Windows issues

## `An Application Control policy has blocked this file`

Seen as `UnsatisfiedLinkError ... lwjgl_vma.dll: An Application Control policy has blocked this file` on start, or as a failed Flashback export (`jniavutil.dll: Can't find dependent libraries`, with `avutil-60.dll` blocked). Windows 11 Smart App Control blocks unsigned DLLs. It affects every launcher.

### Workaround

Windows Security > App & browser control > Smart App Control: turn it off. Then launch or export again.

For Flashback, allowing the export in Windows Security (Defender or Smart App Control) also works. To see the real reason behind a Flashback export error, add the JVM argument `-Dorg.bytedeco.javacpp.logger.debug=true`.

If the blocked DLL comes from a mod's `echoloader` in `%TEMP%`, remove that mod instead. See [Known mod conflicts](../oneclient/mod-conflicts.md).

## OBS Game Capture is black or never hooks (Windows on ARM)

The OBS log says `hook not loaded yet, retrying`. On Snapdragon PCs the game runs on native ARM64 Java (since launcher 2.14.0). OBS picks the x64 capture hook for it, which cannot inject. This is an OBS bug.

### Solution

Use Window Capture or Display Capture in OBS. These cap the recording at the monitor refresh rate.

## Pop-up overlay in game that is not from OneClient

Discord's in-game overlay.

### Solution

Discord settings > Game Overlay > turn it off.

## "Vulkan" error pop-up mentioning `VulcanMessageLib.node` or `CCX-Process`

This comes from Adobe Creative Cloud, not Minecraft or Vulkan. Ignore it for Minecraft, or fix or close Creative Cloud.

## Mouse stops working after using Hone

Windows tweaks applied by the Hone optimizer broke mouse input across the whole system, not only in Minecraft.

### Solution

Undo the Hone tweaks (restore the Windows settings it changed).

## Black flash on alt-tab in borderless fullscreen

Cubes Without Borders "Borderless" mode makes the window cover the monitor exactly. Windows then switches it into fullscreen mode on every focus change, which flashes for about a second. Periodic flashes while the game is unfocused come from Ixeris's default raw input setting.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Slow server join from DNS

Windows took about 11 seconds to look up the server address.

### Solution

Change your DNS server.

## Vulkan crash in `vkDestroySwapchainKHR` (Wondershare DemoCreator)

The game crashes on Vulkan in `vkDestroySwapchainKHR`, also without Polydium. Wondershare DemoCreator leaves a Vulkan capture layer behind, even after it is closed or uninstalled.

### Solution

Delete the `C:\ProgramData\Wondershare DemoCreator 8\CaptureGameHook2` folder (the version number may differ), then restart the game.

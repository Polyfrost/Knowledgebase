---
description: Crashes on 1.21.11 and 26.x involving Polydium, its Vulkan renderer and mods that hook into it.
---

# Crashes (1.21.11 and 26.x)

Crashes on modern versions where Polydium is involved. Most are fixed in a Polydium update. In OneClient, restarting the launcher pulls the latest bundled Polydium.

{% hint style="info" %}
Before anything else, check the mods folder for a Polydium jar the user added by hand (for example an old test or alpha build). It loads instead of the bundled one and causes many of the crashes below. Delete it and restart the launcher.
{% endhint %}

## Crash when minimizing the game or leaving fullscreen (Intel GPU)

Seen on older Intel GPUs with OpenGL on Windows. The crash is in `glBlitFramebuffer`.

Fixed in Polydium 1.4.45. Update (OneClient: restart the launcher).

## Game freezes or crashes when minimized (OpenGL, 26.2 and newer)

Seen on Windows with an AMD integrated GPU and OpenGL. The game hangs while minimized, waiting for the graphics driver, and then crashes or never comes back.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Crash: "Can't use a closed render pass"

`IllegalStateException: Can't use a closed render pass`, sometimes followed by `Close the existing render pass before creating a new one`.

Seen on 26.3 with Render Chest, which is bundled in SkyBlock mods like Skyblocker, SkyHanni, SkyOcean and Odin. It happens at random when glowing mobs are on screen, for example in dungeons. Render Chest and Polydium both swap the main render pass. After this crash, using CrashPatch "Return to game" can leave models drawn huge until you relaunch.

### Solution

Fixed in Polydium 1.4.42. Update (OneClient: restart the launcher).

## Crash: "The deferred sky draws into another target than the main pass"

`IllegalStateException: The deferred sky draws into another target than the main pass`, every frame in a world.

A mod that swaps the main render target (likely RenderScale) breaks Polydium's sky pass.

### Solution

A fix is coming in the first Polydium release after 1.4.39. It falls back to the vanilla sky pass in this case. Update when it is out.

## Native crash on world join with Iris shaders (Vulkan)

`EXCEPTION_ACCESS_VIOLATION` (native crash, `hs_err` log) on the first world frame with a shader pack. Seen on Intel Arc and other GPUs.

### Solution

A fix is coming in the first Polydium release after 1.4.39. Update when it is out.

## Native crash on server join with an old NVIDIA driver

`EXCEPTION_ACCESS_VIOLATION` inside the NVIDIA driver (`hs_err` log). The game closes right after joining a server with no Java exception. Seen on a GeForce GT 710 with a 2020 driver.

The old driver's shader compiler crashes on the translucent terrain pipeline.

### Solution

Update the NVIDIA driver to the newest one for your card. Older Kepler cards still have 47x.xx drivers. VulkanCompat is not needed.

## Black or frozen screen, then a crash, with RenderScale and shaders (Vulkan)

The log shows `missing or closed sampler texture: depth` or `Can't create texture view with closed texture`. RenderScale swaps the render target, and Polydium's Iris support can keep using the old one. Seen on 26.2.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash: `VK_ERROR_DEVICE_LOST`

`GpuDeviceLossException: VK_ERROR_DEVICE_LOST`, `Failed to wait for semaphore`, or "Failed to present image".

There are a few causes:

* **GPU overclock.** Laptop vendor apps like MSI Dragon Center ("Extreme Performance", core or VRAM offsets) can make the GPU unstable. Turn off the overclock or performance mode, or set core and memory offsets to 0.
* **Linux AMD (RADV) after loading a resource pack.** Cause not pinned yet. Temporary, until the fix ships: switch the Graphics API to OpenGL. Open a support ticket with your latest.log so we can track it.

## Crash while recording with ShadowPlay in Compatibility Borderless (Vulkan)

`VK_ERROR_DEVICE_LOST`, `Failed to wait for semaphore`. Seen on NVIDIA with **Fullscreen Mode** set to **Compatibility Borderless** (called **Windowed** without Polydium). In this mode the window is slightly larger than the screen.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash: "5s timeout reached when waiting for VK semaphore"

`5s timeout reached when waiting for VK semaphore`

Seen when the OneClient pack was run in the Modrinth App. That copy had very old Polydium and OneConfig builds.

### Solution

Play through the OneClient launcher so the mods stay up to date.

## Crash: "GPU timeout attempting to acquire next frame" (Vulkan, 1.21.11 to 26.3)

The graphics driver did not give the game a new frame for 5 seconds. Seen on Linux with an AMD card while the game was closing.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash after taking two screenshots quickly (Essential, Vulkan)

`IllegalStateException: Cannot acquire a surface while it is already acquired` at `GpuSurface.acquireNextTexture`, or `The screen image acquired early was not used by its frame`

Essential skips a frame swap when you press F2 while its screenshot toast is still showing. Polydium's Vulkan present was tied to that swap. Flashback could cause the same crash while exporting.

### Solution

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher). If you added a test jar for this, delete it and turn the bundled Polydium back on in the Mods tab.

## Crash right after startup or when the window changes (Vulkan)

`IllegalStateException: Only an acquired image that nothing was copied to can be discarded`

Seen with Polydium 1.5.0 on 26.2 and newer, often a second after the game starts, or when the window size or fullscreen mode changes.

### Solution

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher). If you turned Polydium off or removed it to get in, turn it back on. If you added a test jar for this, delete it.

## Crash with Melinoe (Vulkan)

`EXCEPTION_ACCESS_VIOLATION` at `pc=0x0` right after the title screen.

Melinoe's NanoVG renderer makes OpenGL calls while Polydium runs on Vulkan.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Crash with Odin 0.2.1 (Vulkan, 1.21.11)

The game closes at `pc=0x0`, on the title screen or when you open Odin's settings. Odin draws them with NanoVG, which needs OpenGL.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Game won't launch with VulkanMod installed

`InvalidInjectionException`, for example in xaerolib `MixinRenderType`.

VulkanMod conflicts with Polydium, Sodium and other mods. It is on OneClient's incompatible mods list. Polydium already has its own Vulkan renderer.

### Solution

Remove VulkanMod. To use Vulkan, go to **Video Settings > General > Graphics API** and pick **Vulkan**.

## Crash in Polydium `SortState` mixin with Dawn / Feather jars

A mixin failure on `MeshData$SortState.writeSortedIndexBuffer`.

A whole third-party client (Dawn Client from Feather, plus its libraries) was put in the mods folder. Full third-party clients are not supported inside OneClient.

### Solution

Remove the Dawn and Feather jars.

## Crash: `polydium$multiplyAlpha` with MountOpacity

`InjectionError` in `polydium$multiplyAlpha` (`MixinMountOpacityAlpha`).

An old hand-added Polydium jar loaded instead of the current one. Current Polydium already handles MountOpacity 1.2.6 and newer.

### Solution

Delete any hand-added or test Polydium jars from the instance so the managed version loads.

## Crash at launch in `atio6axx.dll` (AMD)

The game crashes at launch in `atio6axx.dll` during `SDL_GL_LoadLibrary`. Seen on AMD Radeon integrated GPUs. The AMD OpenGL driver crashes while loading.

### Solution

1. Update your AMD graphics driver. This fixed it for a user.
2. Launch the game twice. After the crash, Polydium switches to Vulkan.

## Crash in `igvk64.dll` while typing a command (Intel, Vulkan)

`EXCEPTION_ACCESS_VIOLATION` in `igvk64.dll` on a `ForkJoinPool` worker thread, in `vkCmdCopyBufferToImage` from a font glyph upload. Happens while command suggestions show in chat.

### Solution

Fixed in Polydium 1.4.43. Update (OneClient: restart the launcher).

## Crash after "Save and Quit" in `SDLEventHandler` (26.3)

`EXCEPTION_ACCESS_VIOLATION` in `SDLEventHandler.lambda$handleMouseMotionEvent` right after Save and Quit. A vanilla 26.3 bug: a mouse event is read after its memory is freed.

### Solution

Fixed in Polydium 1.4.43. Update (OneClient: restart the launcher).

## Crash at launch with Cubes Without Borders (26.4)

Mixin apply failure in Polydium's Cubes Without Borders compatibility when `VulkanBackend` loads, on 26.4.

### Solution

Fixed in Polydium 1.4.41. The same kind of startup crash on 26.4.1 with Vulkan is fixed in Polydium 1.4.48. Update (OneClient: restart the launcher).

## Crash in the lobby with a sky pack (Skyboxify, 26.4)

`NullPointerException` in `Vector4f.<init>` from `SkyRenderer.renderSkyDisc`, often right after the PolyPlus lobby loads. Skyboxify draws the sky before the game has set up its sky colour.

### Solution

Known bug, being fixed. Open a support ticket with your crash report.

## Crash in the lobby with Skyboxify 3.6 or 3.6.1 (26.2 and 26.3)

`NullPointerException` in Skyboxify's `renderSkyboxes` while a custom sky is active. The Skyboxify in OneClient's bundle on these versions is older and does not have this bug.

### Solution

Remove the Skyboxify jar you added and turn the bundled one back on. Its developer has a fix waiting.

## Crash with many particles and Iris 1.12.5 (26.4.1)

`ArrayIndexOutOfBoundsException: Index 1235 out of bounds for length 1024` (the numbers vary) in `iris$storeParticleId` or `iris$restoreParticleId`.

It happens when many particles are on screen, for example in a Hypixel lobby or when breaking vines. It happens on Vulkan and OpenGL. Iris 1.12.5 keeps a new list of particle ids, and Polydium's parallel particle code did not grow it.

### Solution

Fixed in Polydium 1.4.47. Update (OneClient: restart the launcher). If you added a test jar for this, delete it and turn the bundled Polydium back on in the Mods tab.

## Crash at startup with Iris on old Intel drivers (Vulkan, 26.3 and newer)

`NullPointerException` in Iris's `VulkanSynchronization.sync`. Iris uses a Vulkan feature (`VK_KHR_synchronization2`) that these drivers do not have.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Random crash with shaders (AMD, Windows, OpenGL)

`EXCEPTION_ACCESS_VIOLATION` with Iris's `applyState` in the crash log. AMD's driver reads past the end of a list that Iris gives it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash while spectating a player in a Flashback replay (26.4)

`IllegalStateException: Expected an AvatarRenderState for the local player`. Entity Culling hides the player you are watching, and Flashback does not expect that.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash at startup with AsyncParticles and Iris (Vulkan, 1.21.11 and 26.1)

A critical mixin injection failure in AsyncParticles' `compat.iris.MixinParticlesRenderState`. Polydium turns off Iris's mixins on Vulkan on these versions, and AsyncParticles hooks into one of them.

### Solution

Fixed in Polydium 1.4.47. Update (OneClient: restart the launcher).

## Crash when it rains with Serene Seasons (1.21.1)

Fixed in Polydium 1.4.47. Update (OneClient: restart the launcher).

## Iris shaders crash on Vulkan when the system language uses other digits

Seen when the system language does not use the digits 0-9.

Fixed in Polydium 1.4.47. Update (OneClient: restart the launcher).

## Kicked with "Network Protocol Error" when joining Hypixel (26.4)

`NullPointerException: Cannot invoke "String.isEmpty()" because "text" is null` in the log, from `DebugEntryTps`. A vanilla bug: the TPS line of the F3 screen is drawn before the server has sent its name. Other causes also show "Network Protocol Error", so check the log first.

### Solution

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Crash when breaking path blocks (Sodium Shadowy Path Blocks)

`NullPointerException: Cannot assign field "field_58161" because "$$4" is null`, with `sspb` in the stack trace. Seen on 1.21.11.

### Solution

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Crash with Horizon water reflections (26.4.1, OpenGL)

`ArrayIndexOutOfBoundsException: Index 12 out of bounds for length 12` in `GlStateManager._bindTexture`, often followed by `colorTexture is null` and `Crash recovery failed`. The game only tracks 12 texture slots, and the terrain shader with Horizon's water reflections uses more.

### Solution

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Crash after minimizing the game (Vulkan, 26.2)

`Attempt to use out of date swapchain` in the crash report after the game was minimized, for example when tabbing back into exclusive fullscreen.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Crash on the first world frame with Bloop and Iris shaders (Vulkan)

`invalid framebuffer attachments`. Bloop on MEDIUM makes its sky target smaller than the world, and Iris merges targets of different sizes.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash every time a world opens after raising render distance very high

Seen on 1.21.11 with render distance set to about 9000 by another mod or by editing options. Sodium crashes on every world open.

Lower the render distance in Video Settings from the main menu. Known bug, being fixed: a stored value that high will reset to a normal one.

## Crash on the first launch in `lwjgl.dll`

The game crashes at `lwjgl.dll+0x10c5` on the first launch, and the next launch works. A bug in older LWJGL versions.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash at startup with a corrupted Indigo config

Fabric API's Indigo config file is damaged, so the game crashes while starting.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher). It resets the file and keeps a copy of the broken one next to it.

## Crash when joining a world with Immersive Portals and Sodium (OpenGL)

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher). On Vulkan, Immersive Portals still crashes when you join a world. Known incompatibility, being looked at. Open a support ticket with your latest.log.

## Crash when a mod adds a chat message (Vulkan)

Some mods add chat messages from a background thread, for example Simple Voice Chat when it can't open your microphone. On Vulkan this can crash the game. Seen on 1.21.11 and newer.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Crash with shader packs and PvPInsight (Vulkan)

Mods that read the terrain draw list, such as PvPInsight, crash the game with a shader pack on. Seen on 1.21.11, 26.1 and 26.2.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Crash when joining a world with Esperium Unbound 1.3 and Sodium Extra

`Failed to find or load pipeline sodium:pipeline/terrain_solid`, with `overlapping use of location 4` earlier in the log. The pack and Sodium Extra use the same shader slot for fog. Seen on 26.4.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash when pasting a schematic with Litematica

`IndexOutOfBoundsException` in malilib `ListData.getFloatAt`. The schematic has an entity, such as an armor stand, with no saved rotation. This can happen with builds converted from Bedrock.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash with Essential's cosmetics (Vulkan, 1.21.11 and 26.1)

`NoSuchMethodError` for `UniversalCraftVulkan.fenceCreate`. Only Polydium 1.5.1 has this bug.

### Solution

Fixed in Polydium 1.5.2. Update (OneClient: restart the launcher).

## Crash with Essential particles and Improved Transparency (1.21.11)

`NullPointerException: Resource is not currently available` at `LevelRenderer.getParticlesTarget`, with Essential in the stack trace.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Hangs at startup, or black screen when quitting (AMD, OpenGL, 26.3 and newer)

Seen with AMD driver versions 32.0.32029 to 32.0.32031 on Windows. It happens now and then, and in vanilla too.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash when a rainbow appears with Particular (Vulkan, 26.3)

`Close the existing render pass before performing additional commands`, with Particular in the stack trace.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash with shader packs on an AMD RX 500 series card (Vulkan, 1.21.11)

The game closes while the shader pack loads, inside the AMD driver. The `hs_err` file shows `vkCreateGraphicsPipelines`. Seen on RX 560 and RX 580. Polydium's Iris support uses a data format that this driver does not support.

Known bug, being fixed. Open a support ticket with your latest.log and the `hs_err_pid` file from the game folder.

## Crash in `nvoglv64.dll` on an old NVIDIA card (Vulkan, 1.21.11)

Seen on GT 710 and similar cards, about a minute after the game starts. The `hs_err` file shows `LiquidGlassComposite`. The NVIDIA driver crashes on WalksyLib's glass effect.

WalksyLib 2.0.14 switches to a simpler glass effect after the game crashes while starting it. Update (OneClient: restart the launcher), then start the game again if it crashes once more.

Still crashing? Open a support ticket with your latest.log and the `hs_err_pid` file from the game folder.

## Crash: "Texture view does not exist" while resource packs load

It happens when the reload fails while a menu is open and **Hide Reload Overlay** is on. The crash hides Minecraft's own recovery, which turns the resource packs off and loads again.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## `ArrayIndexOutOfBoundsException` in `CompactVectorArray.set` (26.3)

The 3D Skin Layers mod can cause this together with Entity Model Features and a resource pack that changes the player model.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash: `Range [0, 0 + 784) out of bounds for length 48` (26.2 and 26.3)

The crash report shows `UniformRing.write`. The second number can be different. Another mod adds its own data to one of Minecraft's shader buffers, and Polydium's buffer is too small for it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash: `Failed to complete GPU fence: 0` (OpenGL)

Seen on AMD integrated graphics on Windows after the monitor turned off. The cause is not known yet.

Open a support ticket with the crash report and the latest.log from that same session.

## Crash when a mod changes or reads a texture while the world is drawn (26.3 and 26.4)

Fixed in Polydium 1.5.4. Update (OneClient: restart the launcher).

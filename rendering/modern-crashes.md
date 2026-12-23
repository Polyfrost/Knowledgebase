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

## Crash: "Pipeline is not valid" (Vulkan)

`IllegalStateException: Pipeline is not valid`, often when opening a menu (from the menu blur pass).

A resource pack or mod ships a shader that does not compile on Vulkan. OpenGL skips the broken shader. Older Polydium versions crashed on Vulkan instead.

### Solution

Fixed in Polydium 1.4.40. Update (OneClient: restart the launcher). If you turned off Polydium, PolyBlur or other mods to get past the crash, turn them back on.

If the log still shows shader errors from a resource pack, the pack is made for an older Minecraft version. For example, its `post_effect/blur.json` uses `minecraft:post/blur`, which 1.21.11 does not have. Get a version of the pack for your Minecraft version, or remove it.

## Crash with Iris 1.12

`java.lang.NoSuchMethodError: 'AbstractTexture net.irisshaders.iris.pbr.TextureTracker.getTexture(int)'`

Iris 1.12 changed a method Polydium calls.

### Solution

Fixed in Polydium 1.4.35. Update (OneClient: restart the launcher), then turn Iris back on.

## Crash: `NoClassDefFoundError: org/polyfrost/polydium/api/PolydiumText`

`NoClassDefFoundError: org/polyfrost/polydium/api/PolydiumText` at `tektonikal.tekst.TextCache.prepare`, or a crash about a missing Polydium text method.

Tekst 2.0.0 and newer needs a newer Polydium than the one loaded. This also happens with an old hand-added Polydium jar or an unreleased Polydium alpha.

### Solution

Update Polydium to 1.4.30 or newer (the released version, not an alpha). Remove any Polydium jar you added by hand so the bundled one loads.

## Crash: `"slots" is null`

`NullPointerException ... VulkanDynamicState.setSlot ... "slots" is null`

A bug in Polydium 1.4.31.

### Solution

Fixed in Polydium 1.4.32. Update (OneClient: restart the launcher).

## Crash: "The deferred sky draws into another target than the main pass"

`IllegalStateException: The deferred sky draws into another target than the main pass`, every frame in a world.

A mod that swaps the main render target (likely RenderScale) breaks Polydium's sky pass.

### Solution

A fix is coming in the first Polydium release after 1.4.39. It falls back to the vanilla sky pass in this case. Update when it is out.

## Native crash on world join with Iris shaders (Vulkan)

`EXCEPTION_ACCESS_VIOLATION` (native crash, `hs_err` log) on the first world frame with a shader pack. Seen on Intel Arc and other GPUs.

### Solution

A fix is coming in the first Polydium release after 1.4.39. Update when it is out.

## Random native crash on 26.2 Vulkan with NVIDIA

`EXCEPTION_ACCESS_VIOLATION` with "Problematic frame: C 0x..." and no module name.

An NVIDIA driver crash triggered by Polydium 1.4.30 while uploading font glyphs.

### Solution

Fixed in Polydium 1.4.31. Update (OneClient: restart the launcher).

## Native crash on server join with an old NVIDIA driver

`EXCEPTION_ACCESS_VIOLATION` inside the NVIDIA driver (`hs_err` log). The game closes right after joining a server with no Java exception. Seen on a GeForce GT 710 with a 2020 driver.

The old driver's shader compiler crashes on the translucent terrain pipeline.

### Solution

Update the NVIDIA driver to the newest one for your card. Older Kepler cards still have 47x.xx drivers. VulkanCompat is not needed.

## Crash: `VK_ERROR_DEVICE_LOST`

`GpuDeviceLossException: VK_ERROR_DEVICE_LOST`, `Failed to wait for semaphore`, or "Failed to present image".

There are a few causes:

* **GPU overclock.** Laptop vendor apps like MSI Dragon Center ("Extreme Performance", core or VRAM offsets) can make the GPU unstable. Turn off the overclock or performance mode, or set core and memory offsets to 0.
* **Polydium bug.** A device lost bug and a hang after device loss were fixed in Polydium updates (1.4.26 and a later release). Update (OneClient: restart the launcher).
* **Linux AMD (RADV) after loading a resource pack.** Cause not pinned yet. Temporary, until the fix ships: switch the Graphics API to OpenGL. Open a support ticket with your latest.log so we can track it.

## Crash: "5s timeout reached when waiting for VK semaphore"

`5s timeout reached when waiting for VK semaphore`

Seen when the OneClient pack was run in the Modrinth App. That copy had very old Polydium and OneConfig builds.

### Solution

Play through the OneClient launcher so the mods stay up to date.

## Crash after taking two screenshots quickly (Essential, Vulkan)

`IllegalStateException: Cannot acquire a surface while it is already acquired` at `GpuSurface.acquireNextTexture`, or `The screen image acquired early was not used by its frame`

Essential skips a frame swap when you press F2 while its screenshot toast is still showing. Polydium's Vulkan present was tied to that swap.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Crash with Melinoe (Vulkan)

`EXCEPTION_ACCESS_VIOLATION` at `pc=0x0` right after the title screen.

Melinoe's NanoVG renderer makes OpenGL calls while Polydium runs on Vulkan.

Known bug. Fixed in the next Polydium update. Restart the launcher once it is out.

## Crash placing a waypoint (wWaypoints)

`Render type wwaypoints_depth_lines does not have OIT pipelines set up`

### Solution

Fixed in Polydium 1.4.23. Update (OneClient: restart the launcher).

## Game won't launch with VulkanMod installed

`InvalidInjectionException`, for example in xaerolib `MixinRenderType`.

VulkanMod conflicts with Polydium, Sodium and other mods. It is on OneClient's incompatible mods list. Polydium already has its own Vulkan renderer.

### Solution

Remove VulkanMod. To use Vulkan, go to **Video Settings > General > Graphics API** and pick **Vulkan**.

## Crash: PolyReflex `VulkanQueueSubmissionMixin` failed

See [PolyReflex](polyreflex.md#crash-on-startup-with-polydium-vulkan).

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
2. Make sure Polydium is 1.4.20 or newer (OneClient: restart the launcher).
3. Launch the game twice. After the crash, Polydium switches to Vulkan.

## Crash on CubeCraft (26.3)

A Polydium bug. Fixed in a Polydium update from November 2026. Update (OneClient: restart the launcher).

## Game hangs on close: "Client shutdown from post-main"

`Client shutdown from post-main`

Hotwire 0.9.7.3 bug with packs that have their own main menu.

### Solution

Fixed in Hotwire 0.9.7.4. Update (OneClient: restart the launcher).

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

## Crash with many particles and Iris 1.12.5 (26.4.1)

`ArrayIndexOutOfBoundsException: Index 1235 out of bounds for length 1024` (the numbers vary) in `iris$storeParticleId` or `iris$restoreParticleId`.

It happens when many particles are on screen, for example in a Hypixel lobby or when breaking vines. It happens on Vulkan and OpenGL. Iris 1.12.5 keeps a new list of particle ids, and Polydium's parallel particle code did not grow it.

### Solution

Fixed in Polydium 1.4.47. Update (OneClient: restart the launcher). If you added a test jar for this, delete it and turn the bundled Polydium back on in the Mods tab.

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

Known bug, being fixed. Open a support ticket with your latest.log.

## Crash when breaking path blocks (Sodium Shadowy Path Blocks)

`NullPointerException: Cannot assign field "field_58161" because "$$4" is null`, with `sspb` in the stack trace. Seen on 1.21.11.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Crash with Horizon water reflections (26.4.1, OpenGL)

`ArrayIndexOutOfBoundsException: Index 12 out of bounds for length 12` in `GlStateManager._bindTexture`, often followed by `colorTexture is null` and `Crash recovery failed`. The game only tracks 12 texture slots, and the terrain shader with Horizon's water reflections uses more.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## Crash after minimizing the game (Vulkan, 26.2)

`Attempt to use out of date swapchain` in the crash report after the window was minimized.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash on the first world frame with Bloop and Iris shaders (Vulkan)

`invalid framebuffer attachments`. Bloop on MEDIUM makes its sky target smaller than the world, and Iris merges targets of different sizes.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Crash every time a world opens after raising render distance very high

Seen on 1.21.11 with render distance set to about 9000 by another mod or by editing options. Sodium crashes on every world open.

Lower the render distance in Video Settings from the main menu. Known bug, being fixed: a stored value that high will reset to a normal one.

## Crash on the first launch in `lwjgl.dll`

The game crashes at `lwjgl.dll+0x10c5` on the first launch, and the next launch works. A bug in older LWJGL versions.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

---
description: Fixes for OneClient games that crash on startup, hang, or fail with Fabric "Incompatible mods" errors.
---

# Game crashes or will not launch

## Find the mod that crashes the game

Open the instance (version) settings and run **Mod Diagnostics**. It tests your mods and names the one causing the crash. Also check [Known mod conflicts](mod-conflicts.md).

After a Mod Diagnostics run, some mod keybinds can be back on their defaults. Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out. Until then, set them again in Controls.

## Fabric "Incompatible mods" after adding jars by hand

Errors such as:

* `PolyPlus requires oneconfig >=1.10.0` or `requires polycompose >=3.1.0`
* `OneConfig 1.11.1 requires PolyCompose >= 3.1.4`
* `Chatting ... requires OneConfig >=1.10.2`
* `Tekst requires polydium >=1.4.29`
* `Critical injection failure` mixin crash
* old bugs that were fixed long ago come back

A jar you added by hand (an old test build, or an old OneConfig, PolyCompose, PolyPlus or Polydium) is still in the mods folder. If you deleted the pack's own jar to add it, the launcher switched the pack's mod off and keeps loading your old jar, even after the pack updates. The launcher log lists these under "External mods" / "Removed mods".

### Solution

1. Open the instance's Mods page and filter by **Local** (hand-added mods show as "Local file").
2. Delete hand-added copies of mods the pack already ships.
3. Turn the pack's own version back on if it is off.
4. Restart the launcher and launch again.

Some Hotwire or MacOS Input Fixes lines in the same error are side effects of the failed check. They go away once the real problem is fixed. If Hotwire still complains, update it to its latest version.

## Mod resolution failed: missing dependency or wrong Minecraft version

Errors such as `Mod resolution failed`, `requires fabric-api`, `requires fabric-language-kotlin`, or a mod that needs a different Minecraft version.

* **Fabric API or Fabric Language Kotlin turned off:** every mod then fails. Turn them back on in the instance's mod list (accept the launcher prompt), then launch.
* **Copied mod without its dependency:** install the missing one, for example Fabric Language Kotlin.
* **Mods for another Minecraft version:** remove them. Examples: a Hotwire build for 26.3 in a 26.2 instance, or the MacOS Input Fixes 1.21.11 build on 26.x. The launcher's crash dialog lists these.

## The launcher keeps the wrong Fabric API version

A 1.21.11 instance does not start because it loads a Fabric API made for 26.1, even after you add the right one again. If an instance has several copies of a mod, the launcher keeps the newest one and does not check its Minecraft version.

Delete all copies of that mod from the instance, then add the one for your Minecraft version.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Mods switched off after updating mods in game

Error: a missing dependency, for example `tekst requires polydium >=1.4.29`, after you updated mods in game with Hotwire.

Updating bundled mods in game removes the jar the launcher placed. The launcher sees that as you removing it, so it switches the mod off, and later updates of that mod also arrive switched off.

### Solution

Known bug, being fixed. In the launcher's Mods page, turn the switched-off mods (for example Polydium or WalksyLib) back on and remove duplicate copies. Open a support ticket with your latest.log so we can track it.

## "Sodium ... breaks Iris" after adding Sodium

Error: `Sodium 0.9.4-beta.1+mc26.2 breaks Iris <=1.11.4`

You added Sodium by hand or with "Install latest" in the mod browser, which picked a beta. It overrides the Sodium that comes with OneClient and does not work with the bundled Iris.

### Solution

Remove the Sodium you added. OneClient already ships a working one.

## Sodium Extra out of step with Sodium after an update

The game will not launch after a pack update on 1.21.11. Re-add Sodium Extra to the instance, then launch.

## Damaged or corrupt files

Errors such as:

* `ZipException: zip END header not found` for a mod jar
* a crash from a corrupt PolyPlus jar or game assets
* an unreadable jar in `.fabric/processedMods`

A file was damaged on disk, often after a crash, forced shutdown, or bad download.

### Solution

1. Open the instance settings and run **Verify Files**. It downloads damaged files again.
2. Run **Verify and Repair**. It also clears the Fabric cache.
3. OneClient 2.16.0 offers Verify Files when the game reads a damaged class, and Verify Files then also clears the cached game jar. Update the launcher.
4. On a flaky network, use another connection (for example a phone hotspot) for the download.

If one mod keeps crashing (for example on window focus), delete it and reinstall it from the launcher.

## `ClassNotFoundException: kotlin.Result` at launch

A file is damaged or missing. Open the instance settings and run **Verify Files**, then launch again.

## Crash window says a mod needs another mod, and **Enable** does not help

For example, "Tekst needs polydium", and Polydium is listed as disabled. The disabled jar is an old version, so the game crashes again after you enable it.

Delete the old disabled jar in the instance's Mods tab, make sure the bundled copy is turned on, and restart the launcher.

Known bug, being fixed.

## "A damaged file crashed the game" naming a resource pack

Error: `Failed to open pack ...` / `java.util.zip.ZipException: invalid CEN header`

The resource pack error is harmless. Minecraft skips that pack. Look for the real cause. In one case it was another client's jar (`dawn-standalone.jar`) in the mods folder. Remove other clients' jars from the mods folder.

## Mods missing, launcher log shows "Access is denied (os error 5)"

Error: `failed to materialize content into the game directory ... .oneclient-tmp': Access is denied. (os error 5)`, then the game fails because OneConfig, PolyCompose or other bundled mods are missing.

A third-party antivirus (for example Bitdefender) locked or quarantined mod files while the launcher placed them.

### Solution

1. Restart the PC, or add the OneClient folder to your antivirus exclusions.
2. Turn back on any mods the launcher switched off.
3. Delete library jars you added by hand (for example `ornithe-standard-libraries`). They replace the bundled version.
4. Launch again.

## Native library blocked by Smart App Control

On Windows 11, the game fails to start because Smart App Control blocks a native library, for example `lwjgl_vma.dll` on 26.2 or LWJGL files on 1.8.9.

The crash on 1.21.11 and 26.1 when it blocks `spirv-cross.dll` is fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

### Workaround

Turn off Smart App Control (Windows Security > App & browser control > Smart App Control). It cannot be turned back on without reinstalling Windows.

## Hangs before the game window appears (26.3, AMD)

The log stops after "Modifying process environment to apply workarounds for the AMD graphics driver...". Seen on an AMD RX 9070 XT. Likely stale or corrupt pack files. On OpenGL with AMD driver 32.0.32029 to 32.0.32031 it can also be [a driver hang](../rendering/modern-crashes.md#hangs-at-startup-or-black-screen-when-quitting-amd-opengl-263-and-newer).

### Workaround

In the instance menu use **Reset**, then **Verify Files**, then launch.

## Crash with exit code `0xc0000409` on 1.8.9 (NVIDIA)

Event Viewer shows NVIDIA "unable to recover from a kernel exception". The cause is unknown and linked to leftover files in an old instance. Reset Instance does not help.

### Workaround

Make a brand new 1.8.9 instance with nothing copied from the old one.

## Forge 1.7.10 does not start: `commons-lang3` fails to download

The download link for `commons-lang3` 3.3.2 in our Forge 1.7.10 files is broken (404).

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Forge setup fails every time: `NoClassDefFoundError` for `GsonBuilder`

Seen with Forge 1.20.1. A library file is most likely damaged but still has the right size, so the launcher does not download it again.

Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out.

## Game will not launch, nothing obvious in the log

Update your GPU driver and launch again.

## Startup crash or hang with VulkanMod or Legacy OptiFabric

* **VulkanMod** hangs at startup. Remove VulkanMod (and RRLS) and use the built-in Polydium Vulkan renderer instead.
* **Legacy OptiFabric** causes a JVM crash (`hs_err` file) on 1.8.9. Remove it.

Both are on the OneClient incompatible-mods list. Do not use "Install anyway" for mods the launcher flags as incompatible. Also see [Known mod conflicts](mod-conflicts.md).

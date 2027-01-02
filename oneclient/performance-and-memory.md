---
description: Low FPS, stutter, freezes and RAM settings in OneClient, and how to send a useful spark profile.
---

# Low FPS, stutter and memory

## FPS lower than another client

Most comparisons with Lunar, Badlion, Prism and others are not fair. Common reasons: a different spot, render distance or settings, F3 graphs open, an FPS cap or VSync on, a much bigger mod list (the OneClient pack has 300 to 450 mods), or a weak iGPU with RAM nearly full.

### What to check

1. Compare in the same spot with the same video settings, FPS Unlimited, VSync off and F3 graphs closed.
2. Make sure Vulkan is active: Options > Video Settings > Graphics API > Prefer Vulkan, restart, and check that F3 shows Vulkan. Custom instances without Polydium run on plain OpenGL. In one case this took FPS from about 200 to about 417.
3. Make sure the performance mods are on. If Sodium, Lithium, ImmediatelyFast, EntityCulling or ModernFix are turned off in the instance's Mods tab, the game runs much slower. Turn them on and restart the game.
4. Still lower? Send F3 screenshots from both clients and a spark link from the same spot (see below) in a support ticket. Badlion can't run spark, so from Badlion send only the FPS number with an F3 screenshot.

### Cosmetics for beating another client

If you were promised cosmetics for this, they come once we confirm OneClient's FPS is better than the other client's on your PC.

## Old or heavily changed instance is slow

Leftover mods and configs in an old or heavily customised instance can cost a lot of FPS. In one case a fresh stock instance gave about 2700 FPS against 1400 to 1500 in the old one. An outdated instance (for example an old Prism 1.8.9 instance) can also be slower than other clients.

### Solution

Make a fresh stock OneClient instance and compare. Move to it and add back only the mods you need.

Also seen:

* **`GL_OUT_OF_MEMORY`, stutter or black screen** in an old custom instance on a weak Intel iGPU. A new stock instance fixed it.
* **FPS dropped on one version after playing another:** delete that version in OneClient and download it again. If you use Dynamic FPS's "run garbage collector" option, turn it off.
* **Blocks appear late when bridging on 1.8.9** on old Intel HD 2500/4000-class GPUs. Very low frame rate causes it. Reinstall OneClient or reset to default settings, and keep the defaults on weak iGPUs.

## How much RAM to give the game

More RAM does not add FPS. Setting it close to your total system RAM makes the PC swap, which causes freezes.

* **Most PCs:** about 8192 MB is plenty. The launcher's upper limit is only a safety cap.
* **8 GB Macs (M1/M2):** set RAM to 3072 MB and keep JVM arguments empty. 4 GB leaves too little for the GPU and system. Older installs may still have a 4096 MB default saved.
* **4 GB PCs:** set the instance max memory to about 1500 MB and close the browser and other apps. The full 26.3 pack needs about 3 GB on its own. Do not set a very low custom max heap.

## Launcher memory keeps growing, huge `cluster-output.log`

Flashback Extras 1.3.3 is broken on Flashback 0.50 and spams an `EditorStateMixin` error every tick. The log grows to gigabytes and the launcher keeps it in memory.

### Workaround

Remove Flashback Extras until it is updated. Delete the huge `cluster-output.log` in the instance folder.

## Launcher uses all memory on startup

Fixed in OneClient launcher 2.16.1. Restart the launcher to update it.

## Keyboard and mouse freeze together for a moment (1.21.11)

Seen on 2-core CPUs with Intel HD graphics. Vanilla Raw Input was off, so Ixeris uses slow mouse polling that starves a weak CPU. This can come from a copied `options.txt`.

### Workaround

Options > Controls > Mouse Settings > **Raw Input: ON**. FPS also goes up. Rare stalls can remain on very weak CPUs.

## FPS stuck at the monitor refresh rate

* **OpenGL on an NVIDIA laptop, VSync off and FPS unlimited:** switch the Graphics API to Vulkan. Also check NVIDIA Control Panel program settings for `javaw` (VSync, Max Frame Rate).
* **1.8.9 fullscreen on Linux Wayland with NVIDIA:** see [Linux](linux.md).

## Stutter on 1.8.9 at High process priority

If the game process runs at High priority, it can stutter. Set `javaw.exe` to Normal priority in Task Manager > Details, or with a registry priority rule.

## Making a spark profile

Spark comes with OneClient. Do not add a second spark jar. If `/sparkc` says `No such command.`, spark is not loaded: turn the Utility bundle back on, or install spark from the launcher's mod browser.

1. Run `/sparkc profiler start` (for lag spikes use `/sparkc profiler start --thread *`). `/spark` is the server command and does not work on most servers.
2. Play for about 60 seconds where the lag happens.
3. Run `/sparkc profiler stop` and send the link from chat.

If the link does not load, stop with `/sparkc profiler stop --save-to-file` and send the `.sparkprofile` file from `config/spark`. See also [Spark logs](../diagnosing_issues/spark.md).

### The profile fails with `Timestamp delta cannot be represented as uint32`

A bug in spark on 1.8.9 and on 26.1 and newer. Every profile fails for up to an hour after it happens. Restart the game and make the profile again.

## Slow start on weak CPUs (1.21.1 and 1.21.11)

StackDeobfuscator, which makes crash reports readable, builds its name cache while mods load. On a 2-core CPU this can add about 20 seconds to startup.

Known bug, being fixed. Open a support ticket with your latest.log.

SmartSearch also loads its search model during startup, which can add a minute or more on a slow PC. SmartSearch 1.2.3 opens its search index in the background, so the start is shorter. Update (OneClient: restart the launcher). It still loads the model at every start.

OneConfig also rebuilds its settings search many times while the game starts, which keeps a slow CPU busy for a minute or two. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Regular lag spikes when Mojang's servers are slow or blocked

The game fetches Mojang's server block list. When that fails, it retries on the render thread, so every retry freezes the game for a moment. Common on networks that block or slow Mojang's hosts.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## The launcher uses more and more RAM

The launcher keeps every image it has shown in memory for an hour, for example while you browse mods.

Known bug, being fixed. Open a support ticket with your launcher log.

## Launcher image cache uses gigabytes of disk space

The launcher never deleted images you saw while browsing. Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out. It then keeps the cache under 512 MB.

## The lobby stays in memory after you use an emote

PolyPlus can keep an old world or the lobby in RAM after you join another world.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The last world stays in memory after you leave it

PolyHitbox and EvergreenHUD can keep the old world in RAM until you join another one. On 1.8.9, OverflowAnimations does this too.

Known bug. Fixed in the next update of each of these mods. Restart the launcher once they are out.

Polydium did this too on 26.1 and newer. Fixed in Polydium 1.5.4. Update (OneClient: restart the launcher).

## More RAM use than expected in singleplayer (26.3 and newer)

Polydium keeps memory for world generation after new chunks stop generating, also after you leave the world. This is only part of the higher RAM use on 26.4.1.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## An instance still uses an old default amount of memory

Older launcher versions copied the default memory into each instance. If the default was lowered later, those instances keep the old number, which can be too much for a PC with little RAM. Press reset on the instance's Memory setting to use the launcher's own value.

A note in the launcher that points this out is being added.

## The game lags in a language other than English

Seen with Turkish on a 2-core CPU. SmartSearch has to prepare the translated settings text for its search, which likely keeps one CPU core busy for a long time.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Mods with pictures in their settings use memory all the time

OneConfig reads the settings of mods that use YACL, and their preview pictures then stay in memory until you close the game. In the OneClient pack this is about 25 MB of RAM and 25 MB of video memory, mostly from Zoomify.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

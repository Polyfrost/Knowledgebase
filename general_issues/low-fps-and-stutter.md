---
description: Low FPS, stutter and lag spikes caused by hardware, Windows or settings rather than the client.
---

# Low FPS and stutter

If the problem only happens with mods you added, see [Known mod conflicts](../oneclient/mod-conflicts.md). For packs, see [Resource pack issues](resource-packs.md).

## Checklist

* Make sure the game runs on the dedicated GPU. F3 shows which GPU is used.
* Turn vsync off and set the FPS limit to unlimited (or a sensible cap, see below).
* Use Vulkan if your GPU supports it.
* Update your GPU drivers.
* Try without Dynamic FPS.
* On integrated GPUs, close Discord, Spotify and browsers.
* When comparing with another client, use the same spot, the same settings and the same packs.
* Still slow? Send a spark profile (`/sparkc profiler start`, then `/sparkc profiler stop`) and an F3 screenshot. See [Spark logs](../diagnosing_issues/spark.md).

## Monitor plugged into the motherboard

On a desktop with a graphics card, the monitor cable is in the motherboard port. The game is then shown through the CPU's integrated GPU (iGPU at 100%, graphics card half idle). FPS can drop from about 1000 to 200.

### Solution

Plug the monitor into the graphics card's ports, not the motherboard.

## Game runs on the integrated GPU (hybrid GPU laptop)

F3 shows an Intel or AMD integrated GPU instead of NVIDIA, and shaders run at about 5 FPS. Common with third-party launchers, which use their own `javaw.exe` with no Windows GPU preference. OneClient sets this for its own Java.

### Solution

* In the OneClient launcher, set the GPU option to Dedicated.
* For other launchers: Windows Settings > System > Display > Graphics, add the launcher's `javaw.exe` and set it to High performance (or set it in the NVIDIA Control Panel).
* Check that F3 now shows the NVIDIA GPU.

## Lag spikes at unlimited FPS on hybrid GPU laptops

Hybrid GPU handoff causes spikes. Other clients do the same.

### Workaround

Cap FPS (about 120), plug the laptop in and use the max performance power mode.

## Low FPS on a laptop on battery

Power saving mode slows the CPU and GPU.

### Solution

Plug the laptop in and set Windows power mode to Best performance. OneClient already ships the usual FPS mods, so adding more FPS mods will not help.

## FPS drops the longer you play (overheating)

The GPU or CPU overheats and throttles. `nvidia-smi` shows `HW/SW Thermal Slowdown Active`, or the CPU sits near 98 C. Vanilla and other clients drop the same way.

### Solution

* Check temperatures with HWiNFO.
* Clean the fans, raise the back of the laptop or use a cooling pad.
* Cap FPS (for example 144).

## FPS slowly drops, toggling fullscreen brings it back

Seen on Windows with AMD X3D CPUs. Vanilla and other launchers drop too, so it is Windows (power plan, core parking or scheduling), not the client.

### Workaround

Press F11 twice to restore FPS. For a lasting fix, use a High Performance power plan and turn off core parking. A driver reinstall can also help.

## System RAM full

Task Manager shows memory near 100% (and on HDDs, disk at 100%). Windows pages memory to disk, so the game freezes, goes "Not responding", lags when you alt-tab, or has random spikes. Big packs (400+ mods) on about 4 GB of RAM freeze on other launchers too.

### Solution

* Close browsers, Discord, Spotify and heavy antivirus while playing.
* Do not give the game more than about half your RAM. 4 to 6 GB is enough for most packs. 14 GB on a 16 GB PC leaves nothing for Windows.
* Reset RAM and Java arguments to the launcher defaults.
* Use fewer mods and a lower render distance on low RAM PCs.
* Make sure the Windows page file is on.

## Low FPS even though CPU and GPU usage look low

The game is limited by one thread (the render thread). One busy thread out of 16 shows as a low total CPU %, and the GPU idles while it waits. On OpenGL with NVIDIA, all driver work lands on that thread.

### Solution

Use Vulkan instead of OpenGL. One stock instance went from about 220-740 FPS to about 950-1270 FPS. In big custom packs, entity cosmetic mods cost the most in busy hubs (Entity Texture Features / Entity Model Features, WaveyCapes, Mount Opacity, Tier Tagger, PolyHitbox). Disabling them gave about 10-20% more FPS.

## Weak or very old GPU

Old or entry level GPUs (for example GT 610, GT 710, GT 730, entry level laptop GPUs) are the limit. Other launchers get the same or lower FPS.

### Solution

* Lower render distance first (about 6 to 8). It has the biggest effect.
* Use fast leaves and packs without tall grass.
* If FPS drops with the inventory open, set Menu Background Blur to 0 (or turn blur off in Blur+). One GT 610 went from 32 to 200 FPS.
* Close background apps to cut spikes on 4-thread CPUs.

## Integrated GPU shared with Discord or Spotify

On laptops with an integrated GPU, a Discord call, Spotify or a browser uses the same GPU and FPS drops.

### Solution

Close them while playing, or turn off hardware acceleration in those apps.

## GPU usage near 100% on 1.8.9

FPS is uncapped (thousands of FPS), so the GPU works flat out. This is expected.

### Solution

Set an FPS cap in video settings, for example your monitor refresh rate or a bit above.

## Low FPS in fullscreen with NVIDIA vsync forced

Vertical sync is forced in the NVIDIA Control Panel.

### Solution

Set Vertical sync in the NVIDIA Control Panel to Off or "Use the 3D application setting".

## Stutter on a 4-thread CPU (1.8.9)

The game's process priority was raised, which starves other threads.

### Solution

Set the game back to Normal process priority.

## Low FPS with shaders in busy server hubs

Hubs use many item display entities. With shaders, each one is drawn twice (main view and shadow pass). Lunar caches static entities, so it looks much faster in the same spot.

### Workaround

Turn off entity shadows in the shaderpack settings (for example Complementary Unbound or Reimagined). One user went from 50 to 80-90 FPS in the same hub.

## Another client shows much higher FPS

* Some launchers turn on frame generation, so their counter includes generated frames. Turn it off before comparing.
* On macOS, other clients may have Sodium Extra's "reduce resolution on macOS" on, so they render fewer pixels. Compare with the same resolution setting.
* Packs often differ in mod count, render distance and entity count. Compare in the same world and spot with the same settings.

## Very low FPS that nothing fixes (Windows)

In one case on an old GPU, FPS stayed very low until Windows was reinstalled. It then went to 100-250. A broken Windows install can be the cause when everything else checks out.

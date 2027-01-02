---
description: Where to find Polydium, Argentum and other rendering settings, and common how-to questions.
---

# Rendering settings and how-tos

Answers to common questions about Polydium, Argentum and the other rendering mods. Most of these are not bugs.

## Switch between Vulkan and OpenGL

Polydium has its own Vulkan renderer on 1.8.9 and on 1.21.11 and newer. For 1.8.9, see "Vulkan on 1.8.9" below.

1. Open **Video Settings > General > Graphics API**.
2. Pick **Vulkan** or **OpenGL**.
3. Restart the game.

F3 shows which backend is in use.

Notes:

* Vulkan is available on 1.8.9 and on 1.21.11 and newer. 1.21.1 only has OpenGL.
* Polydium switches NVIDIA GPUs to Vulkan on its own. If Vulkan gives you problems, open a support ticket with your latest.log.
* On 1.21.11 and 26.1, the **Graphics API** option is missing when a mod that does not work with Polydium's Vulkan is installed: Photonics, Modern UI, Longview, Physics Mod or Distant Horizons 2.x. Sodium 0.9.0 and 0.9.1 hide it too. The game then uses OpenGL. An update that keeps the option visible and names the mod is being worked on.
* Do not install VulkanMod to get Vulkan. See [Crashes](modern-crashes.md#game-wont-launch-with-vulkanmod-installed).

## Vulkan on 1.8.9

Polydium 1.5.0 for 1.8.9, released on December 28, 2026, adds an experimental Vulkan renderer. OneClient gets it with a bundle update, so restart the launcher to check for it.

* It turns on by itself on Apple silicon and on computers with a dedicated graphics card.
* The game goes back to OpenGL if Vulkan can't start.
* Polydium 1.5.1 for 1.8.9 sends every frame to the display and lets the graphics driver drop the extra ones.
* To choose it yourself, use **Graphics API** on the Polydium page in Video Settings.

If something looks wrong or crashes, open a support ticket with your latest.log.

## Draw entities only up to a distance (1.8.9)

Polydium 1.5.0 for 1.8.9 adds an **Entity Distance** slider on the Polydium page in Video Settings. It goes from 8 to 120 blocks and starts at the vanilla distance.

## New performance options in Polydium 1.6.0 (1.8.9)

They are in Video Settings and all off by default. Update (OneClient: restart the launcher).

* **Display Decoupler**, with settings for shown frames and input polls. It ignores the FPS limit while it is on. It does not make fake frames. It can skip some drawing on frames your monitor never shows, so those frames cost less.
* **No Pause Between Frames**, **Read the Clock Once** and **Only Send Changes**.
* How often lighting, the debug screen, the tab list and the sidebar update.
* Toggles for sky, clouds, weather, particles and name tags, and an FPS counter.

Polydium 1.6.0 also fixes a memory leak on Vulkan each time shaders load again, for example after you change resource packs.

## Where are the Polydium settings?

**OneConfig > Performance > Polydium**. Some Polydium options, such as **Capture-Friendly Borderless**, are also in **Video Settings**.

**Experimental Borderless** (Polydium 1.4.22 and newer):

* Off by default.
* Applies the next time the game enters fullscreen. No restart needed.
* Disables G-Sync and FreeSync.
* Can fix low FPS in normal borderless fullscreen, because normal borderless is composed by Windows.

## Shader packs

* **Iris** shader packs work on Vulkan on 1.21.11 and newer, with Iris installed. On 1.21.11, 26.1 and 26.2 this needs Polydium 1.5.0. Update (OneClient: restart the launcher).
* **Beryl** shaders need VulkanMod and cannot run on Polydium's Vulkan renderer. Use Iris shaders instead.
* **Voxy** does not render on Polydium's Vulkan backend yet. Support is in progress.

## F3 shows "T0: Fallback" on NVIDIA (OpenGL)

On 26.3, vanilla turns off persistent buffer mapping on all NVIDIA OpenGL drivers, so Sodium uses its fallback path. This is expected.

To change it, turn on **NVIDIA Persistent Buffers** in the Polydium settings and restart. F3 then shows "Mapped". It is off by default because it causes lag spikes on some setups, and the FPS gain on Windows was small in testing.

## `/polydium gpuprofile` command is missing

The GPU profiler is off by default. Add this to the instance's JVM arguments, restart, then run `/polydium gpuprofile`:

```
-Dpolydium.gpuProfiler=true
```

## F3 shows GPU usage near 99% on Vulkan (1.21.11 and 26.1)

The number is wrong. On Vulkan it is based on CPU time, so other tools can show a much lower GPU usage at the same moment.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Change the HUD FPS on 1.8.9 Polydium

Polydium for 1.8.9 has no in-game settings screen yet.

1. Open the instance folder, then `config/polydium.json`.
2. Set `"hudFps"` to the value you want. `0` turns it off.
3. Restart the game.

## F3 coordinates update only a few times per second (1.8.9)

Argentum Extras **Steady Debug HUD** is on by default. It refreshes F3 info every 250 ms to save CPU.

Go to **Video Settings > Argentum Extras > Debug HUD** and either set **Debug HUD Refresh Interval** to `0` (every frame) or `50`, or turn off **Steady Debug HUD**.

## OptiFine capes on 1.8.9

OptiFine capes and cosmetics already work in OneClient 1.8.9 through Cera (part of the performance bundle). They are on by default. You do not need to install OptiFine.

If capes are missing:

* Check that the performance bundle is enabled.
* Check **Video Settings > Entities > OptiFine Cosmetics** is on.

Your own cape only shows if your account owns an OptiFine cape.

## Can't find Shader Packs on 1.8.9

Go to **Options > Shader Packs**, or the **Shader Packs** tab in Video Settings. It only shows when Cera is installed.

## Armor is invisible on 1.8.9

The Argentum setting **Equipment > Armor** is off. Turn it back on.

## Custom sky from a pack does not show (1.8.9)

* **The sky is one flat color:** open Video Settings, go to **Environment** under Argentum Extras, turn on **Sky** and press **Apply**. Turning it off also hides pack skies.
* **You see the vanilla sky:** turn on **Custom Sky** in Cera's **Colors** page.
* **PolyTime is on:** some packs have no sky for a few minutes around sunrise, and PolyTime's first preset is in that time. Pick another time in PolyTime.

## Custom sky disappears in rain or snow (1.8.9)

This is intended and matches OptiFine. Custom sky layers default to `weather=clear` and fade out in rain. Shader packs also make the sky overcast in rain.

To keep a layer in bad weather, edit the pack's `mcpatcher/sky/world0/skyN.properties` and set:

```
weather=clear rain thunder
```

## Sky flashes when you kill someone or die (1.8.9)

The server spawns a lightning bolt as a kill effect, and lightning brightens the sky for 2 ticks. **RenderTweaks > Lightning Bolt > Disable Lightning** hides the bolt. A RenderTweaks update will also remove the sky flash.

## Hide a fishing bobber hooked onto you

On 1.21.11 and 26.1 to 26.3, turn on **Render Tweaks > Fishing Bobber > Hide Bobbers Hooked On You**.

## Keep Vulkan when you also play 1.8.9

If 1.8.9 and a modern version share the same `.minecraft` folder, launching 1.8.9 rewrites `options.txt`. Minecraft 26.2 and newer can then go back to OpenGL. Pick Vulkan again in the settings when that happens.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Tab as a hotbar key swaps the wrong slot (26.4)

With a hotbar or offhand key bound to Tab, an arrow key, Enter or Space, pressing it over an item swaps the helmet or first slot instead.

Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher).

## Turn off randomly rotated blocks (1.8.9)

Cera's **Natural Textures** turns blocks such as end stone in different directions, and it is on by default. To make every block face the same way, go to Video Settings > World and turn off **Natural Textures**.

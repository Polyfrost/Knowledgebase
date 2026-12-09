---
description: Third-party mods known to crash or break OneClient and Polyfrost mods.
---

# Known mod conflicts

If the game crashes, will not launch, or something breaks right after you added mods, check this list first. Removing the mod named here fixed the issue for users. If your mod is not listed, use [Binary search](../diagnosing_issues/binary_search.md) to find it.

## Crashes or will not launch

| Mod | Symptom | Fix |
| --- | --- | --- |
| QuickDraw | Crash on startup mentioning a mixin `@Invoker` in Polydium | Remove QuickDraw. It caches transformed classes across launches. |
| Legacy LWJGL3 (`legacy-lwjgl3`) | 1.8.9 crash on startup (`NoSuchMethodError` in `org.lwjgl.opengl.Display`) | Remove it. |
| Legacy OptiFabric | 1.8.9 JVM crash (`hs_err_pid` file) | Remove it. The launcher warns about it; do not pick "Install anyway". |
| HitColorX | Game will not load | Remove HitColorX. |
| SimpleNicknames | Crash on startup | Remove SimpleNicknames. |
| Glowing Emissive Ores (`geo_mod`) | Crash | Remove it. |

## Other problems

| Mod | Symptom | Fix |
| --- | --- | --- |
| Krypton together with e4mc | Cannot join or open singleplayer worlds | Remove Krypton. |
| Nvidium | Low FPS | Remove Nvidium and use Polydium's Vulkan renderer instead. |
| gla (macOS older than 15.4) | 1.8.9 menus and GUI are invisible | Disable gla, or update macOS to 15.4 or newer. |
| BestSaturation resource pack | Armor trims look grey on 26.x | Disable the pack. It replaces the trim textures. |

## Old test jars

If the launcher says **Fabric incompatible mods** after an update, check for jars you added by hand, such as a test build a developer sent you. Old versions of PolyCompose, OneConfig or PolyPlus in the mods folder block the newer bundled ones. Delete the hand-added jar and restart the launcher.

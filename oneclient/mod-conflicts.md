---
description: Third-party mods known to crash or break OneClient and Polyfrost mods.
---

# Known mod conflicts

If the game crashes, will not launch, or something breaks right after you added mods, check this list first and follow the fix for your mod. If your mod is not listed, use [Binary search](../diagnosing_issues/binary_search.md) to find it. For mod options that only look like bugs, see [Third-party mod settings that look like bugs](../general_issues/third-party-mod-settings.md).

Hotwire may turn off the crashing mod instead of letting the game crash. See [Hotwire issues](../general_issues/hotwire.md).

## Crashes or will not launch

| Mod | Symptom | Fix |
| --- | --- | --- |
| QuickDraw | Crash on startup mentioning a mixin `@Invoker` in Polydium | Remove QuickDraw. It caches transformed classes across launches. |
| AsyncParticles early alphas (26.1.0b-alpha.1 to 26.1.0c-alpha.3, 26.2.0c-alpha.1 to 26.2.0c-alpha.3) | Crash at startup on 26.1 and 26.2 | Update AsyncParticles. |
| Legacy LWJGL3 (`legacy-lwjgl3`) | 1.8.9 crash on startup (`NoSuchMethodError` in `org.lwjgl.opengl.Display`) | Remove it. |
| Legacy OptiFabric | 1.8.9 JVM crash (`hs_err_pid` file) | Remove it. The launcher warns about it; do not pick "Install anyway". |
| HitColorX | Game will not load | Remove HitColorX. |
| SimpleNicknames | Crash on startup | Remove SimpleNicknames. |
| a mod that just makes the game more annoying (Ragebait Edition) 1.57 (26.4.1) | Crash at startup, with `a_mod_that_just_makes_the_game_more_annoying` in the first error | Remove it. It clashes with Entity Texture Features while that loads its settings. |
| ChunkDebug 2.9.1 | Crash in the PolyPlus lobby when the window is resized, `"dimensions" is null` in `ChunkDebugMap.loadDimensions` | Known bug, being fixed. Open a support ticket with your latest.log so we can track it. |
| Glowing Emissive Ores (`geo_mod`) | Crash | Remove it. |
| QuickDraw (macOS) | `NoSuchMethodError` for names like `...$polydium_$md$...` or `...$fabric-particles-v1_$md$...`, or `Ticking Particle` | Remove QuickDraw and relaunch. |
| HitColorX with CookeyMod | Stuck on the loading screen, `Duplicate bind name Sampler1` | Remove HitColorX (or CookeyMod). Both add the same sampler to the armor shader. |
| SimpleNicknames with Noxesium | `IncompatibleClassChangeError: ... GameProfile ... not permitted subclass of ... Identity` | Remove SimpleNicknames. It bundles its own Adventure API. |
| Geyser-Fabric with LibJF | `NoClassDefFoundError` for a `cloud` `minecraft-extras` class, game closes at startup (26.2, 26.3) | Known incompatibility, being fixed. Open a support ticket with your latest.log. |
| Krypton with e4mc | `MixinTransformerError` / `Critical injection failure` on `ServerLoginPacketListenerImpl`, or `@Redirect conflict. Skipping krypton` | Both redirect the same login code. Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher). |
| Custom Scoreboard 1.14.2 with SkyBlock Item List (26.2, 26.3) | Crash on startup with a crafting recipe in the item list favorites | Fixed: OneClient went back to Custom Scoreboard 1.14.1. Restart the launcher. |
| A Good Place (26.4.1) | Game will not launch, it asks for Minecraft 26.4 | Fixed in OneClient. Restart the launcher. |
| SpecSpoof 1.4.2 with rose_bush 2.0.0 (1.21.11) | `NoClassDefFoundError` for a `rose_bush` class, game does not start | Remove SpecSpoof until it updates. It needs classes that rose_bush 2.0.0 no longer has. |
| VexBot 3.3.59 | Singleplayer worlds do not load | It clashes with Very Many Players. Update VexBot to 3.4.0 or newer. |
| TxFastLoad 1.0.0 | Black window at startup, after the loading bar | It clashes with PolyPlus's startup screen. Known bug, being fixed. Open a support ticket with your latest.log so we can track it. |
| Inventory Expanded 0.2.5 with Iris 1.12.3 (26.3) | Crash at launch or when a world opens, `matinventory$drawShadowCasters` in `MatIrisShadowMixin` | Known bug, being fixed. Open a support ticket with your latest.log so we can track it. |
| My Totem Doll 2.3.0 to 2.4.0 | One CPU core is busy all the time | Update it to 2.6.0 or newer. There is no fixed version for 1.21.11 yet. |
| My Totem Doll 2.3.3 (1.21.11) | Crash when a menu opens, `TotemDollGuiElementRenderer` in the `hs_err` file on Vulkan, or `Color texture is closed` on OpenGL | The mod draws to a texture it already closed. Its developer knows about it. Remove it until it is fixed. |
| ZakoOpt 2.1.12 with Polydium (1.21.11) | Invisible or black mobs, wrong textures, or a crash with `Not building!` | Both mods reuse the same ImmediatelyFast buffers. Remove ZakoOpt until it is fixed. Its developer has a report. Mobs that vanish at some camera angles, also on 26.3, are a Polydium bug that is being fixed. |
| FramedBlocks Unofficial Fabric 12.0.0 with Continuity (1.21.11) | Crash with `IncompatibleClassChangeError` and `getAppearance` | It adds a NeoForge class to every block that clashes with Fabric API. Remove FramedBlocks Unofficial Fabric. |
| Sogar PvP Aqua resource pack | Name tags above other players are hidden, a little visible when sneaking | The pack has an outdated text shader. Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher). |
| Natural Motion Blur with OBS game capture (Vulkan) | `VK_ERROR_DEVICE_LOST` crash mid-game while OBS is open | Remove Natural Motion Blur and use the bundled PolyBlur instead. |
| Blur+ 6.4.0 (1.21.11 to 26.3) | Crash at startup or when a book opens, `Scanned 0 target(s)` in `MixinBookViewScreen` | A bug in Blur+ 6.4.0. The OneClient bundle uses a version without it. Restart the launcher. If you added Blur+ 6.4.0 yourself, delete that copy. |
| The Interstice with Smooth Scrolling Refurbished 1.1.4 (1.21.1) | Crash when you open the world list | Both mods change the same scrollbar. A fix for Smooth Scrolling Refurbished is being made. Remove The Interstice until then. |
| No Redstone Lag 1.1.1 (26.3) | `ConcurrentModificationException` in `SoundLimiter.shouldDrop`, or Hotwire turns it off | A bug in No Redstone Lag. Remove it. |
| Bobby with Dynamic Multi World on (1.21.11) | Crash when you join, `EOFException` in Bobby `Region.read`, or `NbtCrashException` | A file in Bobby's cache is damaged. Known bug, being fixed. To join until then, close the game and delete the `.bobby` folder in the game folder. This only removes saved far chunks. Open a support ticket with the crash report. |
| Vivecraft with Iris on Vulkan (1.21.11 and 26.1) | Crash at startup that names `LevelRendererAccessor` | A Polydium bug. Known bug, being fixed. Open a support ticket with your latest.log. |
| Voxy 0.2.16-beta (1.21.11) | The game does not start and says Voxy needs an older Sodium | OneClient ships Sodium 0.8.15, and this Voxy version only accepts up to 0.8.12. Known bug, being fixed. Remove Voxy until then. |
| Throwing Disc | Cannot join servers | Remove Throwing Disc. |
| Xaero's Minimap added with Hotwire while the game runs (Vulkan, 1.21.11) | Crash when the minimap draws | Fixed in the Hotwire 0.9.8.3 betas. Update (OneClient: restart the launcher). |
| Snowy Spirit or Supplementaries (1.21.1 and 26.1.2) | Crash when the game starts, `VoxelVolumeApi` in the crash report | They need a newer Polytone than the one OneClient ships. Known bug, being fixed. Open a support ticket with the crash report. |
| Flashback added with Hotwire while the game runs (26.1.2 and newer) | Crash when you open a replay, `NullPointerException` in ModernFix | Restart the game once after you add Flashback. A ModernFix fix is being made. |
| Text Customiser with Polydium or Tekst 1.0.0 (1.21.1) | Text and text shadows have the wrong colors | Known bug, being fixed. Open a support ticket with your latest.log. |
| Essential (Forge mods on 1.8.9) | The game does not start when Essential cannot download itself | Check your internet connection and start the game again. Known bug, being fixed in ForgeCompat. Open a support ticket with your latest.log. |
| Hybrid Birds 1.3.4 | Crash with `Unable to find model file hybrid_birds:entity/seagull/baby_seagull` | The mod has no model for baby seagulls, so the game crashes when one is on screen. The developer has fixed it, but no version with the fix is out yet. Remove Hybrid Birds until then. |
| BuildPrint 0.6.0 (1.21.1 and newer) | PolyPlus features that servers control do not work | Both mods use the same server channel. Known bug, being fixed. Open a support ticket with your latest.log. |
| Mercurizer | Its startup benchmark and integrated graphics warning never show | They only start from Minecraft's own title screen, which PolyPlus replaces. Known bug, being fixed. Open a support ticket with your latest.log. |
| Respackopts with Pack Folders (older than 26.3) | Clicking Resource Packs does nothing | Known bug, being fixed. Open a support ticket with your latest.log. |
| More Culling | Breaks other mods | You do not need it. It gives no extra FPS with OneClient. Remove it. |
| MWE 4.11 (Forge, 1.8.9) | Crash when joining a world, `NoSuchMethodError` for `getPrefixes` | Known bug, being fixed in ForgeCompat. Open a support ticket with your latest.log. |
| Carpet PVP | Sword blocking pose or right-click animation looks wrong | Known incompatibility, being looked at. Open a support ticket with your latest.log. |
| Spatial GUI | Crash on startup (`spatialGUI$pokeHand` in `HandRendererMixin`), or crash when a server transfers you | The startup crash is fixed in Spatial GUI 1.13.2-hotfix (26.3). Update Spatial GUI. If it still crashes, remove it. |
| totem_highlight 1.0.0 | `InvalidMixinException` (`HandledScreenMixin`) | Remove totem_highlight. |
| Flashback Studio 0.2.1 (1.21.11 to 26.2) | Crash when you click in a replay, `EXCEPTION_ACCESS_VIOLATION` with `ImGui.nIsPopupOpen` in the `hs_err` file | A bug in Flashback Studio. A Polydium fix is being made. Remove Flashback Studio until then. |
| Client Projectiles 1.1.2 (26.2 and newer) | Crash when a splash potion is thrown, `EventBuffer.addEntity` in the crash report | A bug in Client Projectiles that its developer knows about. A Polydium fix is being made. Remove the mod until then. |
| HeroBot with SnapClip | Critical injection failure on `canSeeWorld` in WorldRenderer | Remove one of them. Removing SnapClip lets you keep HeroBot. |
| Totem Party Popper with Totem Tweaks | `InjectionError ... tpp.mixins.json:TotemRenderMixin ... @ModifyConstant ... Scanned 0 targets` | Remove one of them. |
| Totem Pop Chams 1.1.1 (26.3 and newer) | Crash when a totem pops, `Render pass color attachment count must match pipeline color target state count` | Its wireframe mode does not work on these versions. Known incompatibility, being fixed. Open a support ticket with your latest.log. |
| polinex-loader | Game exits with `exit code 173` | Remove polinex-loader. |
| Mods with `echoloader` | `UnsatisfiedLinkError: An Application Control policy has blocked this file` in preLaunch of mod `echoloader` | Remove that mod. It extracts an unsigned DLL that Windows blocks. |
| Velaris.jar (mod id `clumps`) | JVM crash, `hs_err` log points at Velaris.jar | Remove Velaris.jar. |
| Purxiy loader | Crash | Remove it. |
| Combat Hitboxes (`combat-hitboxes`) | Game won't launch, PolyHitbox lists it as incompatible | Remove it. PolyHitbox does the same job, including hitbox colour on hover. |
| True Window 1.0.3 | FPS drops for about a second when you tab back into the game | Remove True Window. Its borderless mode makes the driver rebuild the window on every focus change. Polydium has its own borderless fullscreen. |
| autofastxp | Crash in preLaunch, mixin class `com.example.mixin.client.ExampleClientMixin` not found | Remove it. The jar ships an unedited template mixin config, so it can never load. |
| CustomMc / customminecraft | Crash (TitleScreen mixin on 1.21.6+) | Remove it. |
| Smart FPS Booster | `NoSuchMethodError: KeyBinding.<init>(String, InputUtil$Type, int, String)` | Remove it. It was built for an older Minecraft. The OneClient crash dialog shows "A mod does not fit this version of Minecraft" for this kind of crash. |
| Smart Block Placement 2.1 | `NoClassDefFoundError` or mixin target not found at startup | Built for another Minecraft version. Remove it or get the build for your version. |
| Clean F3 0.4.9 | `NoClassDefFoundError` or mixin target not found at startup | Built for another Minecraft version. Delete a hand-added Clean F3 jar, the pack ships its own. If it is the bundled copy: Known bug, being fixed. Open a support ticket with your latest.log. |
| Kind's Crystal Optimizer 1.6.3 | Crash at "Initializing game" on 26.x, `NoClassDefFoundError` for `class_8710` | Remove it. It is listed for 26.x but only works on 1.21.x. |
| Spreak Indicator 0.2.2 | Crash on 26.2, missing `@Shadow getCameraPlayer` in `GuiMixin` | Remove it. Not updated for 26.2. |
| Custom Shield Break Sound 1.0.1 (1.21.11) | `NoClassDefFoundError: main/walksy/lib/core/gui/impl/BaseScreen` | Remove Custom Shield Break Sound. |
| Custom Shield Break Sound 1.1.1 (26.2) | The game does not start, the log says it needs WalksyLib below 2.0.0 | Remove it until it supports WalksyLib 2. The bundled Shield Statuses and Shield Fixes need WalksyLib 2. |
| Crosshair Addons older than 2.2.0 (26.2) | The game does not start, WalksyLib 2 is not compatible with it | Update Crosshair Addons to 2.2.0 or newer. |
| VanillaEnchantmentPlus (or another mod needing Forge Config API Port) | `NoClassDefFoundError: net/neoforged/fml/config/IConfigSpec` | Install Forge Config API Port, or remove the mod. |
| Item Placer 2 (`ipla`) and akilib | `NoSuchFieldError: REPLACE_ATOMIC` in Forge Config API Port | Remove both. They ship an old copy of night-config. |
| ExploitPreventer 1.2.1 | `InvalidInjectionException` in `KeyMappingRegistryImplMixin` (26.3) | Update to 1.2.2 or newer, or remove it. |
| PlacementDelay (broken build) | Missing mixin class, jar version shows `${version}` | Remove that jar. |
| skipservercheck | Mixin crash at startup | Remove it. It is a server-side mod. |
| Spring Addon DAoT | `InvalidInjectionException: springdaot.mixins.json:dannys.ModNetworkingMixin` | Use versions that match your Danny's AoT, or remove the addon. |
| viafabricplus-bedrock 1.2.0 | `NoClassDefFoundError: ...ProtocolSlot`, mixin failure in `MixinProtocolVersionMetadata` | Remove the bedrock addon until it updates, or downgrade ViaFabricPlus. |
| Reese's Sodium Options, Sodium Extra, Silicon | `2 mods need Sodium` | Remove Reese's Sodium Options. It pins a different Sodium than the bundled Sodium Extra. Remove Silicon on 26.3, it only supports 1.21 to 1.21.11. |
| Sodium or a Sodium add-on updated by hand | Fabric incompatible mods screen (for example "Sodium 0.9.4 incompatible with Iris 1.11.4", "Sodium Extra requires Sodium 0.9.2"), lobby breaks, crash on server join, `OcclusionCuller` mixin error | Keep the Sodium version the pack ships. Remove the hand-added Sodium or add-on and re-add it from Browse, or update Sodium, Iris and all add-ons together. |
| Sodium Extra 0.9.2 added by hand (26.2) | F3 shows the crosshair but no text | A bug in 0.9.2, fixed in 0.9.3. Remove your copy and turn the bundled Sodium Extra back on. |
| Debugify or Client Commands (with ModernFix) | `MIXINEXTRAS:EXPRESSION is not a valid injection point specifier` | Known bug, being fixed. Open a support ticket with your latest.log. Remove Client Commands if it fails. Temporary, until the fix ships: put `mixinextras-fabric-0.5.5.jar` from Maven Central in the mods folder so the newer MixinExtras wins. |
| Packed Packs | `NullPointerException` ... `Config.get()` in `packed_packs MinecraftMixin.addAdditionalFolders` | The config is empty. Delete `OneClient/.minecraft/config/packed_packs/config.json` (the shared `.minecraft`, not the instance folder). |
| Gamma Utils | `ArithmeticException: / by zero` in `SodiumConfigBuilder` | Open `config/gammautils.json` and set `"gammaStep"` above 0 (for example 5 or 10). |
| CIT Resewn Continuation | `NullPointerException: Components not bound yet` on the title screen | Known bug, being fixed. Open a support ticket with your latest.log. Triggered when another mod (for example HD Skins) draws an item on the title screen. |
| Meteor Client | `NullPointerException: Components not bound yet` (AutoTool `ItemListSetting.load`) | Meteor is a cheat client. It is not supported. |
| XaeroShare 1.3.1 | Crash or freeze on joining a world, `IndexOutOfBoundsException` at `InputConstants.isKeyDown` | Rebind XaeroShare's "Share" key in Controls, or remove XaeroShare. |
| Random Cutscene 1.1.0 / 1.2.0 (with Iris) | `IllegalStateException: Tried to access entity ID before ID assignment` | Remove Random Cutscene. |
| Lithium 0.27.0 on 26.4.1 | Crash at launch, a Lithium `LevelChunkMixin` injection fails | Update Lithium to 0.27.1. Mods you added for 26.4 need their 26.4.1 versions. |
| Secondary Keybind 1.1.0 on 26.x | Crash at launch, `IllegalClassLoadError` on `KeyBindingAccessor`, entrypoint `secondarykeybind` | Remove it. Its newest version is for 1.21.11. |
| Immersive Portals 6.0.7 with Iris | Crash at start, `NoSuchFieldException: pipeline` in Immersive Portals' Iris support | Known incompatibility, being fixed. Open a support ticket with your latest.log. |
| Shoulder Surfing 5.3.1 with Iris 1.12.3 | `Cannot assign shadow shader SHADOW_TRANSLUCENT to main pipeline shouldersurfing:pipeline/glint_translucent` | Fixed in Shoulder Surfing 5.4.0. Update it. |
| Better Hitreg+ with Armor Damage Tint (1.21.11) | Black menu, or the lobby falls back to the vanilla title screen. The log shows `@Redirect conflict` and an `InjectionError` from `better-pvp.mixins.json` | Remove one of the two. Both tint armor on hit and change the same code. This is not the normal Better Hitreg mod. |
| Immersive Interfaces 0.8.3 (26.3) | Stretched streaks of GUI text and icons over the PolyPlus server list | Known incompatibility, being looked at. Open a support ticket with your latest.log. |
| Voxy with Iris on Vulkan | `IllegalStateException` at `voxy.client.TimingStatistics$TimeSampler.reset` every frame | Known incompatibility, being looked at. Open a support ticket with your latest.log. Remove Voxy until then. |
| Voxy 0.2.20-beta (26.3) | Lobby falls back to the vanilla menu, worlds fail to load, `MixinTransformerError` on Sodium `DefaultChunkRenderer` | Disable Voxy until a version for the new Sodium (0.2.21+) is out. |
| Devonian 1.37.9 | Crash entering SkyBlock dungeons, `Cannot dereference handle with no underlying resource` | Disable Devonian until a fixed version is released. |
| Time & Weather Changer with wWaypoints | `NullPointerException` in `wwaypoints$openSneakSettings` when opening Time & Weather Changer settings | Remove Time & Weather Changer and use PolyTime and PolyWeather instead. |
| Cosmetica with PolyNametag (1.21.11 and newer) | `NoSuchElementException` in `onSubmitNametag`, often next to a mannequin or when you open your inventory | Known bug, being fixed in PolyNametag. Open a support ticket with the crash report. If you cannot play until then, remove Cosmetica. |
| Mine Frame Gen | `Cannot configure a surface while it is acquired` | Remove Mine Frame Gen. |
| Frostbyte Improved Inventory | Crash on shulker tooltip (`NullPointerException`) | Remove it. |
| Sodium LOD Renderer Fixer with Bobby | Crash | Remove one of them. |
| VulkanMod (and RRLS) | Crash or hang at startup (xaerolib mixin clash) | Remove VulkanMod and RRLS. OneClient has its own Vulkan backend (Polydium). |
| Essential (1.21.11, Vulkan) | `ClassCastException` `VulkanGpuTexture` cannot be cast to `GlTexture` in `TintVanillaButtonsEffect`, on the main menu or Esc menu | Fixed in Polydium 1.4.41. Update (OneClient: restart the launcher). |
| Essential | Random JVM crash (heap corruption in a compiler thread) | Disable Essential. |
| Old Tekst jar | Game will not launch | Delete the old Tekst file from the mods folder. |
| Cart Optimizer | `ConcurrentModificationException` in `ExplosionOptimizer.processPendingExplosions` | Remove Cart Optimizer. |
| Unstable Kingdoms 1.0.53 with C2ME | Crash at startup (`Bootstrap`), `BlendedNoiseMixin` `@WrapOperation` cannot inject | Remove Unstable Kingdoms until it updates. |
| Shine 3.1 (Polydium) | The sky is drawn over the terrain | Known bug, being fixed. Open a support ticket with your latest.log. |
| Shine 3.1 on Vulkan (1.21.11) | Crash when joining a world, `NoSuchMethodException` for `shouldUploadSodiumUniformsForRegion` | Known bug, being fixed. Open a support ticket with your latest.log. |
| Shine 2.0.0 on Vulkan (1.21.11) | Its effects, such as Colored Light, do not show | Shine draws them with OpenGL calls, which do nothing on Vulkan. Known bug, being fixed. Open a support ticket with your latest.log. |
| Voxy with Polydium (Indirect Terrain Draws) | Holes in the terrain near you, sky shows through the ground (Linux, Mesa drivers) | Voxy leaves a GPU buffer active that Mesa then uses for Polydium's terrain. Known bug, being fixed. Open a support ticket with your latest.log. |
| Vitrail 0.13.0-beta | `MixinShaderChunkRenderer` fails to apply on Sodium 0.9.4 | Built for another Sodium. Remove Vitrail until it updates. |
| Pickup Animations 1.0 with SkyHanni 9.8.0 (26.2) | `Matrix3x2fStack` push limit crash in item decorations, often after earlier recovered crashes | Known incompatibility, being looked at. Remove Pickup Animations if the game will not stay open. |
| Opticore 1.1.2.3 (26.2) | `NoClassDefFoundError: ...LevelRenderPassRenderContext` at startup | Remove Opticore. |
| Dawn or Feather client jars (for example `dawn-standalone.jar`) | Crash on launch, misleading Sodium, mixin or "Failed to open pack" errors | Remove the other client's jars from the mods folder. |

## Low FPS or freezes

| Mod | Symptom | Fix |
| --- | --- | --- |
| Nvidium (often with Voxy) | Low FPS, for example 700 down to 40 | Remove Nvidium (and Voxy) and use Polydium's Vulkan renderer instead. One user went from 40 to 529 FPS. |
| mc-armor-hud, Armor Durability HUD | FPS loss | These read their config file from disk every frame. Known incompatibility, being looked at. Open a support ticket with a spark profile. EvergreenHUD's Armor HUD does the same job. |
| bauloo_styles | FPS spikes in a custom pack (12-26% of the render thread) | Known incompatibility, being looked at. Open a support ticket with a spark profile. |
| rimulib 1.3.4 with Zoomify | Zoom does nothing | A bug in rimulib that needs a rimulib update. Known incompatibility, being looked at. |
| Bobby | Freeze of about 300 ms when the server teleports you or you change arena | Reduced in Polydium 1.4.44. Update (OneClient: restart the launcher). On a slow disk it can still freeze when you join or change dimension, which is being fixed. Open a support ticket with a spark profile. |
| Bobby with Dynamic Multi World on | FPS drops every few seconds | While it merges saved worlds, Bobby writes its whole world list again and again. Known bug, being fixed. Open a support ticket with a spark profile. |
| Bobby with Dynamic Multi World on | Some saved far chunks are gone after Bobby merges two worlds | Known bug, being fixed. Open a support ticket with your latest.log. |
| Bobby with BactroMod | 1-2 second freezes | Known incompatibility, being looked at. Open a support ticket with a spark profile. |
| Bobby with Hold That Chunk | Lower FPS on big packs | Known incompatibility, being looked at. Open a support ticket with a spark profile. |
| Bobby with C2ME | Crash when you leave a world or open a Keyframe replay, `CancellationException` in Bobby `Worlds$CopyJob` | Happens while Bobby's Dynamic Multi World is merging worlds. Known bug, being fixed. Open a support ticket with your latest.log. |
| Lomka 1.1.0 (1.8.9) | Crash on launch, `InjectionError` on `World` that names `sarcio` and `lomka` | Clashes with the bundled Sarcio 1.2.2. A Sarcio fix is being made. Remove Lomka until it is out. |
| Xaero's World Map and Simple Voice Chat | Short freeze on every server join, switch or disconnect | Known bug, being fixed. Open a support ticket with a spark profile. |
| Simple Voice Chat (1.21.11) | Input freezes for a few seconds on the first singleplayer world join | Fixed in Polydium 1.4.44. Update (OneClient: restart the launcher). |
| Reflex AntiLag (OpenGL) | Game freezes about 20 seconds when switching shader packs | Known incompatibility, being looked at. Open a support ticket with your latest.log. |
| Krypton | Hard freezes on servers | Known incompatibility, being looked at. Open a support ticket with a spark profile. |
| Legacy Dynamic FPS (1.8.9) | FPS problems when the window is unfocused | Remove it. It clashes with the client's own background FPS handling. |
| StableFPS | Uneven frames or lag spikes, `Method overwrite conflict for limitDisplayFPS` in the log | Remove StableFPS. Polydium and Ixeris already do frame pacing and off-thread input, and it replaces their frame limiter. |
| ParaMax | FPS far lower than in other launchers with the same mods | ParaMax's frame pacer holds frames back. Remove ParaMax. Polydium and Ixeris already do frame pacing. |
| Blur+ | Big FPS drop with inventory or chat open | Known bug, being fixed. Open a support ticket with a spark profile. |
| BetterGrassify (26.4) | Low FPS | Known incompatibility, being looked at. Open a support ticket with a spark profile. |
| Better Statistics Screen | Lag in the stats screen | Known bug, being fixed. Open a support ticket with a spark profile. |
| Orbital+ 1.4 (1.21.11 and newer) | Low FPS with many players around | Known bug, being fixed. Open a support ticket with a spark profile. |
| Fireball Fight Utils 1.0.0 (1.8.9) | Lag spikes while placing blocks | It checks the server address again on every block lookup. The problem is in that mod, so report it to its developer. |
| Litematica (1.21.11 to 26.3) | Small stutters while playing | It saves a debug file to disk when nothing changed. Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher). |
| Litematica with TweakerMore 3.35.0 (1.21.11 to 26.4) | The Load Schematic screen has no buttons at the bottom | TweakerMore does not support the Litematica versions from December 27, 2026 yet, such as 0.30.3 on 26.4. A fix is being made. Schematics load again without TweakerMore. |
| LIMBO Dimension Datapack 4.0.1 (`limbo-dimension-datapack`) | Singleplayer world stalls for seconds with many players or bots, everyone moves in slow steps | Every second it checks each player's full data once for every other player. Run `/schedule clear limbo:main` to test it. If the world is fast again, remove the mod. Back up the world first if you built in the Limbo dimension. |
| Streamproof 0.3.3 with Tekst or Gnetum (1.21.11) | Chat has a black box over its text, and HUD parts flicker. With Tekst, chat text you hid **still shows in recordings and streams**. | Known incompatibility. A fix for Tekst is being made. Do not rely on Streamproof to hide chat until then. Remove it if you need to read chat. |
| Litematica with a very large schematic | Freezes when you turn the camera | It builds every newly visible part of the schematic in one frame. Known bug, being fixed. Open a support ticket with a spark profile. |
| Litematica | FPS drops when you move the render layer, even far away from the schematic | It rebuilds the whole schematic on every layer change. Known bug, being fixed. Open a support ticket with a spark profile. |
| Litematica with a very large schematic (Vulkan) | Very low FPS, garbage on screen, or `VK_ERROR_OUT_OF_DEVICE_MEMORY` | The schematic's block outlines can fill the GPU memory. Known bug, being fixed. Open a support ticket with your latest.log. |

## Other problems

| Mod | Symptom | Fix |
| --- | --- | --- |
| Raw Input Buffer with Ixeris | Camera locks and will not turn, menus still work | Remove Raw Input Buffer. Ixeris already does the same job, and OneClient now blocks the pair. |
| Stella 1.0.8 (26.4) | Dragging items across slots gets stuck until you press the other mouse button | A bug in Stella on 26.4. Known incompatibility, being fixed. Open a support ticket with your latest.log. |
| FastServerPings (1.21.11 and newer) | Every saved server shows Offline in the Servers page, even though you can join them | FastServerPings' own pinger fails on some networks. Run `/fastping togglefastping` to use the normal pinger. A Polydium fallback for this is being added. |
| Krypton together with e4mc | Cannot join or open singleplayer worlds | Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher). |
| LibrGetter 4.0.1 | Vanilla title screen instead of the PolyPlus lobby, `Lobby scene tick failed` in the log | Known bug, being fixed. Open a support ticket with your latest.log so we can track it. |
| HitDelayFix 1.1.6 (1.8.9) | Render distance keeps dropping to 2 | This build lowers the render distance itself. Remove it. |
| SGVK | Terrain beyond the render distance flickers | It also flickers without any Polyfrost mod. Report it to SGVK's developer. |
| Spyglass Astronomy 1.0.20 (1.21.11) | Vanilla title screen instead of the PolyPlus lobby, `Lobby scene tick failed` in the log | Known bug, being fixed. Open a support ticket with your latest.log so we can track it. |
| Serene Seasons | Lobby closes back to the vanilla menu, `Lobby scene extract failed` in the log | Known bug, being fixed. Open a support ticket with your latest.log so we can track it. |
| PvPInsight alpha.16.1 and alpha.17 (1.21.11) | On PvPHQ, "Loading terrain..." and "Reconfiguring..." repeat forever after a server switch | Remove PvPInsight. The loop stops without it. |
| BetterNickname 1.2.0 (Forge, 1.8.9) | Missing from the mods list, `NoClassDefFoundError` for `ReceivePacketEvent` in the log | Fixed in ForgeCompat 1.1.13. Update (OneClient: restart the launcher). |
| Better Night Vision 1.0.4 (1.21.1, 1.21.11) | Crash when the camera has night vision and you do not, for example in a replay | Fixed in Polydium 1.5.1. Update (OneClient: restart the launcher). |
| HyInfo 3.4.0 (1.8.9) | Tab list names, stats and heads do not line up | Fixed: OneClient went back to HyInfo 3.3.2. Restart the launcher. |
| Nvidium | Low FPS | Remove Nvidium and use Polydium's Vulkan renderer instead. |
| Nvidium on OpenGL (26.3) | `ClassCastException` with `ReopenedMainPass`, CrashPatch may blame Flashback | Remove Nvidium and use Polydium's Vulkan renderer instead. |
| gla (macOS older than 15.4) | 1.8.9 menus and GUI are invisible | Update macOS to 15.4 or newer. On older macOS: Known bug, being fixed. Open a support ticket with your latest.log. |
| BestSaturation resource pack | Armor trims look grey on 26.x | Disable the pack. It replaces the trim textures. |
| Ixeris | Flashback replay camera will not rotate or moves in the pause menu | Fixed in Ixeris 4.7.1. Update (OneClient: restart the launcher). |
| Ixeris | Hotbar key + click (attribute swaps) not registering | Known bug, being fixed. Open a support ticket with your latest.log. |
| Ixeris | W (or another held key) stops registering for a moment, or clicks double | Known bug, being fixed. Open a support ticket with your latest.log. |
| Ixeris | Mouse or camera randomly snaps | Known bug, being fixed. Open a support ticket with your latest.log. |
| Ixeris | Axiom editor panels cannot be resized, mouse jitter | Known bug, being fixed. Open a support ticket with your latest.log. |
| Ixeris | Periodic black flashes while the game is unfocused | Known bug, being fixed. Open a support ticket with your latest.log. See [Windows issues](../general_issues/windows.md). |
| Exordium | Hotbar, hearts and XP bar missing unless a menu is open | Fixed in VanillaHUD 3.5.24. Update (OneClient: restart the launcher). |
| Keyyyyyyyy 3.2.0 (1.8.9) | Hotbar number keys stop working for a few seconds | Remove it. It turns on key repeat in game. |
| Legacy GUI Blur with PolyBlur (1.8.9) | Inventory and screen go black | Known bug, being fixed. Open a support ticket with your latest.log. |
| Better Screens (1.8.9) | Achievement lines draw outside the window, or content is clipped | Fixed in Better Screens 4.1.1. Update (OneClient: restart the launcher). |
| Smooth Loading Screen with Screencapper | Screenshots on every world switch | Known incompatibility, being looked at. Open a support ticket with your latest.log. |
| Impact Frames (older versions) | PolyPlus lobby GUI hidden | Update Impact Frames to 1.2.1.9-IMBLIND or newer. |
| Simple Voice Chat 2.6.x | Kicked for exceeding the packet rate limit | Known bug. Fixed in Simple Voice Chat 2.7.0. Restart the launcher once it is out. See [Network and server issues](../general_issues/network-and-servers.md). |
| Windows Priority Boost (MinecraftMMCSS) | Other apps' audio (Mumble, voice chat) gets choppy, or FPS is much lower while the game is focused than when alt-tabbed | It starves other apps' audio threads. Known bug, being fixed. Open a support ticket with your latest.log. |
| OpSec Enhanced | Disconnect with `Rendersystem called from wrong thread` on server transfer | Remove OpSec Enhanced. |
| TCDCommons 5.1.0 and newer (Better Statistics Screen) | Crash or disconnect when a server switches you, for example on Minehut, `Missing 'LocalPlayer' instance` | Known bug, being fixed. Open a support ticket with your latest.log. |
| LabyVoice 0.15.0 | Empty panel on the title screen | Known incompatibility, being looked at. Open a support ticket with your latest.log. |
| NotSoEssential | Essential's buttons break, or the friends tab is gone | Remove NotSoEssential until a fixed release is out. It removes the friends tab on purpose. |
| Essential | Magenta title screen with Vulkan on macOS | Known incompatibility, being looked at. Open a support ticket with your latest.log. See [macOS issues](../general_issues/macos.md). |
| Voxygen with Very Many Players | Voxy / Voxygen issues | Known incompatibility, being looked at. Open a support ticket with your latest.log. |
| Third-party motion blur mod | Choppy or ghosted menus | Known incompatibility, being looked at. Open a support ticket with your latest.log. |
| Blur+ on 26.4 | Not available | Blur+ has no 26.4 version yet. |
| crosshairindicator | Crosshair 1 px off centre | Known incompatibility, being looked at. Open a support ticket with your latest.log. |
| ReplayMod | Any ReplayMod problem, for example replays playing back wrong on some servers (Minemen) | Not supported. Use Keyframe instead. It ships with OneClient. |
| Flashback Extras 1.3.3 | Broken with Flashback 0.50.0 | Remove it until it updates. |
| Xaero's World Map 1.5.4 (copied from Prism) | Outdated | Update Xaero's World Map. |
| Detail Armor Bar 5.3.2 | Wrong armor bar texture | Update to 5.3.3-beta.1. |
| No Miss 1.0 and SpearSwapper (1.21.11) | The spear swap key does nothing when you are not aiming at a mob | No Miss cancels attack clicks at air, which also cancels the spear lunge. Press **N** to turn No Miss off until it is fixed. No Miss 1.1 fixes it, but only for 26.2 and newer. A fix for older versions is being added to Polydium. |

## Unofficial mod builds

An old, unofficial Meteor Client build was found on an account that got hacked. Unofficial builds are a common way to steal accounts. Download mods only from Modrinth, CurseForge or the mod's own site. If you ran one, remove it, change your Microsoft password and secure the account.

## Old test jars

If the launcher says **Fabric incompatible mods** after an update, check for jars you added by hand, such as a test build a developer sent you. Old versions of PolyCompose, OneConfig or PolyPlus in the mods folder block the newer bundled ones. Delete the hand-added jar and restart the launcher.

Old test or debug jars also cause odd crashes, mixin errors, unmet dependencies (for example `OneConfig 1.11.2 needs polycompose >= 3.1.5`) and very low FPS, since debug builds are slower. Keep only one jar per mod (for example only one Polydium), turn the bundled copies back on and use the normal release. On 1.8.9, an old Argentum test jar next to the bundled Cera 1.3.1 crashes every launch (`NameTagBatchMixin`). A Cera jar older than 1.3.1 does not start with the bundled Custom Block Highlight 2.98. Ask support for a rebuilt jar if you still need one.

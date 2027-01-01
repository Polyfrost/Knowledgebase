---
description: Options in third-party mods that users report as client bugs, and where to turn them off.
---

# Third-party mod settings that look like bugs

For mods that crash or conflict, see [Known mod conflicts](../oneclient/mod-conflicts.md).

## Camera stops turning or stays aimed one way (Tweakeroo)

Tweakeroo's **Aim Lock** (`tweakAimLock`) is on. It cancels all turning. Snap Aim, Free Camera and Elytra Camera can do similar things. Open Tweakeroo's config (X+C) > Feature Toggles and turn off Aim Lock.

## Very low FPS with Xaero's Minimap

Xaero's Minimap **Safe Mode** rebuilds the minimap on the CPU every frame. Turn it off in Xaero's Minimap settings > Misc. If it is greyed out as "(Server-enforced)", the server forces it. In one case FPS went from about 120 to 480-600.

## "OOF" hurt sound

ViaFabricPlus settings > Visual > turn off "Replace hurt sound with OOF sound".

## Attack cooldown indicator resets while mining

Debugify's MC-118740 fix shows the real cooldown: digging really resets it, vanilla just hides that. To get the vanilla display back, turn off the MC-118740 fix in Debugify and restart.

## Black or dark blocks at the Bed Wars build limit

HyBedWars **Height Overlay** (on by default) darkens blocks at the map's height limit. HyBedWars config > Restylers > turn off Height Overlay or lower its opacity. HyBridge has the same overlay for The Bridge.

Large dark see-through shapes in the empty sky at the height limit are a bug in the same overlay. Known bug, being fixed.

## HyBedWars: the height overlay does not show on 4v4 maps

The height list HyBedWars and Hytils use has no entry for Cryptic, Frost, Gardens, Lions Temple, Picnic and Ruins. They are being added. No mod update is needed: once they are in, restart the game to get them.

## HyBedWars: bed colors are wrong on Treenan or Gingerbread Town

The bed list HyBedWars uses had no entry for these maps. They were added on December 31, 2026. Restart the game to get them. No mod update is needed.

Still wrong, or wrong on another map? Open a support ticket with the map name and a screenshot of each bed.

## ChatBlock does not block a message

Each ChatBlock list entry is a regex that must match the whole message, not just part of it. A bare name only blocks a message that is exactly that name. Wrap it like `.*Name.*` to block any message that contains it.

## Mouse wheel moves item tooltips, or tooltips scroll by themselves

The Tooltip Scroll mod does this on purpose. Use its keybinds instead of the wheel.

In the creative inventory, scrolling the item list also moves the tooltip, until it is off the screen. Known bug. Fixed in the next Polydium update. Restart the launcher once it is out.

## Extra info in tooltips

That is Jade. Turn Jade off in the mods list.

## "Blocked a silent command" toast

The toast comes from GamblerPlus (its "Block silent commands" / AutopayGuard setting). It names whichever mod hooks command sending (for example PolyPlus or Architectury), not the mod that sent the command. Allow that mod in GamblerPlus settings, or turn off "Block silent commands". If you do not have GamblerPlus, search your mod configs for "silent command".

## F3 shows a latency timeline

Reflex AntiLag draws its timeline and latency numbers in F3. Turn those options off in Reflex AntiLag, or remove it.

## F3 shows `HUD: 34 fps T: 60 (3 passes)`

Gnetum draws the HUD at a capped rate, split over passes, to save FPS. It is not a cap on game FPS. Normal.

## Your own skin shows as the default skin

Simple Nick Hider's **Hide Skin** option. Turn it off. If the skin is still default, close the game, delete `.minecraft/assets/skins` to clear the skin cache and relaunch.

## Odd sounds when items drop

LootBeams plays its own sounds for dropped items. Turn off its sound option.

## Small angels follow you and talk in chat

PVP Optimizer adds these on purpose. Turn them off in its settings, or remove it.

## Chat stutters in fights (HQ Tiers)

HQ Tiers rebuilds the whole chat history each time it fetches tier data (about 300 ms stutters). Turn off its "chat stats" setting.

## SkyBlock: left click acts like middle click in chests

LegacySkyblock's **Middle Click GUI Items** exclude list only matches English chest titles. In other languages, island chests are not excluded. Turn the option off, or switch the game language to English.

## Song lyrics float in the world and shaders reflect them

The Show The Lyrics mod draws lyrics as 3D text on purpose. Switch it to its 2D / HUD mode, or remove it.

## Glint looks blocky or different

Custom Glint overrides the pack's glint. Classic Glint only replaces armor glint. Remove Custom Glint if you do not want it.

## Lag in Better Statistics Screen

The stats screen does heavy work every frame at unlimited FPS. Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## Bad hit registration compared to other clients

A broken config of a hit registration mod you added. Delete that mod's config file or remove the mod. Reinstall the instance if needed.

## Subtitles are English only on 1.8.9

The subtitles come from the SoundFix mod, which only ships English text. Translations need a SoundFix update.

## Game hangs on quit with Baritone or EffectMC

Their shutdown threads are slow. Harmless. Wait or close the window.

## Game freezes when leaving a Flashback replay

Flashback finishes work on exit. A short freeze is normal, so wait first.

If it never recovers and stays on "Saving worlds": Fixed in Polydium 1.5.0. Update (OneClient: restart the launcher).

## Skyblocker or SkyHanni features missing on 26.3

They have no 26.3 builds yet, so they do not load. Play SkyBlock on the 26.2 instance until they update.

## Essential cosmetic shows skin outer layers on top

Black Bar Concealer renames skin textures, so Essential cannot mask the layers.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Stalls when tabbing back in (Dynamic FPS)

Dynamic FPS **Run garbage collector** (off by default) forces a full garbage collection while the game is unfocused or hidden. Turn it off in both the unfocused and invisible settings.

## AutoReconnect does not reconnect after "Timed out"

The AutoReconnect mod (arrf) skips timeouts by default, with or without PolyPlus. You only get its manual Reconnect button.

In Mod Menu, open AutoReconnect > Conditions and remove `disconnect.timeout` from **Condition Keys**.

## Show player stats in chat when a Bed Wars game starts

The Mellow mod (1.8.9, on Modrinth) can do this. Turn on Stats > **Print Stats to Chat**. **Minimum BedWars FKDR** limits it to strong players.

## Clear water does not work on servers (Sodium Extra)

Sodium Extra only changes water fog in singleplayer and on servers that allow it. This is intended.

## Walking turns a chest tracker on and off (MaLiLib)

MaLiLib's `enableChestDataTracker` hotkey is bound to W. It has no key by default. Open MaLiLib's hotkey settings and clear it.

## Sword stays low while using riptide with a trident in the offhand

Vanilla also raises the sword. Debugify's MC-127970 fix only moves the hand that holds the trident. To get the vanilla look, turn off MC-127970 in Mod Menu > **Debugify** > **Basic Fixes** and restart the game.

## Hide Foliage leaves flowers (Render Tweaks)

**Hide Foliage** only covers grass-like plants, such as grass and ferns. This is how the option works.

## SkyBlock: the amount you type on a sign is not used

Clicking **Done** sometimes does nothing, for example when withdrawing from the bank. Seen on 26.3. When the click closes the sign, Polydium can also count it as a use click in the world. It happens if your use key is the left mouse button. Pressing Escape also submits the sign and does not have this problem.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Can I get banned for Favorita?

We know of no bans for it. When a shift-click would hit a locked slot, Favorita replaces it with several normal clicks in the same tick, which a strict server could notice. The server's own rules decide what is allowed.

## Shine: fog and mist do not show

Shine's fog and mist are particles. With Minecraft's **Particles** video setting on Minimal, none of them show, and on Decreased only some do. Set it to All.

## Clicking a chat message such as [ACCEPT] does nothing

A mod that rewrites chat, for example to shorten ranks or channel names, can turn the message into plain text and remove its click action. Check the mods you added yourself. If you make the mod, edit each part of the message and keep its style instead of building a new message from `getFormattedText()`.

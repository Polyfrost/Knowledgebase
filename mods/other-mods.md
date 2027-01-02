---
description: Known issues and answers for smaller mods found in Polyfrost packs.
---

# Other mods

## Shield Statuses: opponent's disabled shield stays green (26.x)

Your own disabled shield turns red, but an opponent's stays green. Raise Sound Limit Simplified handles sound packets off the game thread, so Shield Statuses never sees the shield-disable sound. Both ship with OneClient.

Known bug, being fixed.

## Sound cuts out with many sounds at once (Raise Sound Limit Simplified)

Sounds cut out several times a second when lots of things make noise at once, for example a big item farm. Raise Sound Limit Simplified ships with OneClient.

Known bug, being fixed. Open a support ticket with your latest.log.

## Steam opens "Spacewar" when the game starts (Controlify)

Controlify 4.0.0 starts Steam's controller support by default, and Steam shows it as the app "Spacewar".

Fixed in Controlify 4.1.0, which asks first. Update (OneClient: restart the launcher).

## Gnetum: low FPS on Intel integrated graphics

Gnetum drew its whole HUD cache every frame, which is expensive on low-end integrated GPUs.

### Solution

Fixed in Gnetum 4.8.0 for 1.21.11 and newer. Update (OneClient: restart the launcher). If FPS is still low, open a support ticket with your `latest.log` and a spark profile.

## Gnetum: a huge item texture covers the screen after resizing the hotbar

Gnetum's HUD downscale misdraws after scaling the hotbar in the HUD editor. Seen on Intel integrated graphics.

### Solution

Known bug, being fixed. Open a support ticket with your `latest.log` so we can track it.

## Gnetum: first-person hand drawn over the hotbar (26.3)

Gnetum and OneConfig draw the HUD in the wrong order.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Forge mods

OneClient's ForgeCompat aims to run every Forge 1.8.9 mod, cheat-like ones included. If a 1.8.9 Forge mod doesn't load or breaks, open a support ticket with the mod's name and where you downloaded it, or send the jar, and we'll add support.

ForgeCompat skips ChatTriggers for now, so `/ct` says "Unknown command". The log shows `Skipping blacklisted Forge mod`.

Forge on modern Minecraft versions is not supported.

The `.forgecompat` folder in the instance keeps a cache for every old ForgeCompat version, which can take more than 100 MB each. ForgeCompat 1.1.13 deletes the old ones.

### Fixed in ForgeCompat 1.1.13

Update (OneClient: restart the launcher). Outside OneClient, ForgeCompat now also needs Fabric Language Kotlin.

* **Antimations crashes when a world loads.**
* **HitSpan loses its settings and HUDs.**
* **Mods made for OneConfig 0 crash, or lose their settings, HUDs or keybinds.** Their HUDs also stay in place now when you resize the window.
* **Chat messages from those mods show color codes such as `&a` as text.**
* **Voxyl, ChromaticForge's Chat and Environmental are blocked.**
* **The game crashes at startup when a mod names a mixin config that is not in its jar.**
* **Some mod settings go back to default every time you start the game.** This happened to config files saved as UTF-16.
* **Replays break with Forge mods that hook into the server connection.**

## ForgeCompat: crash with InstantCapes or MCLabs (1.8.9)

* **InstantCapes:** the crash names `getSkinMap`.
* **MCLabs:** the game crashes at startup because a mixin target such as `func_175068_a` is not found.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## ForgeCompat: Gui Scale Mod does nothing (1.8.9)

`/guiscale` is an unknown command. ForgeCompat did not load the main part of mods that are built only as a coremod.

Fixed in ForgeCompat 1.1.13. Update (OneClient: restart the launcher).

## ForgeCompat: Xaero's World Map stuck on "Preparing World Map" (1.8.9)

The Forge Xaero's World Map stays on "Preparing World Map...", or opening waypoints from the map crashes with `NullPointerException` in `GuiWaypoints` ("this.displayedWorld is null").

Fixed in ForgeCompat 1.1.11. Update (in Prism, reimport the pack).

## PolyZoom: zoom sensitivity not lowered with Aim Utils (1.8.9)

Aim Utils 1.5 overrides mouse sensitivity, which drops PolyZoom's sensitivity change. Known incompatibility. Fixed in the next Aim Utils update. Update Aim Utils once it is out.

## Gamma Utils or PolyFullBright is gone (BetterGamma)

OneClient replaced both with BetterGamma in December 2026. It imports your old settings the first time it starts. Toggle fullbright with **G**, `/bettergamma toggle`, or BetterGamma's switch in the OneConfig mod list. New installs start with it on in 1.8.9 and off in 1.21 and newer.

## BetterGamma: blue or purple tint with fullbright on

Fixed in BetterGamma 2.3.3. Update (OneClient: restart the launcher).

## BetterGamma: pink or lavender blocks during some games (1.8.9)

A server boss bar that darkens the sky also tints the light while fullbright is on. Seen on Hypixel.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## BetterGamma: fullbright does not work with some resource packs (1.8.9)

Packs with a custom lightmap overrode fullbright through Cera. Fixed in BetterGamma 2.3.5. Update (OneClient: restart the launcher).

## Freelook zooms out instead of switching instantly

Freelook's **Smooth camera** default makes it ease out instead of switching instantly. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Freelook: kicked from some servers on join (1.8.9)

Some servers kick you right after joining, with an error such as `Invaid payload capacity`. Freelook 2.3.5 sends its handshake to every server, even ones that do not support it.

Fixed in Freelook 3.0.0. Update (OneClient: restart the launcher).

## MountOpacity: hide the horse or camel head while riding

Turn on **Hide Horse Head** or **Hide Camel Head**. First person only. The 1.8.9 version does not have these options yet.

## MountOpacity: armor preview missing in the smithing table

MountOpacity hid the armor stand in the smithing table screen. Fixed in MountOpacity 1.2.10 (1.21.11 and newer). Update (OneClient: restart the launcher).

## PolyNametag: nametag shows in the inventory preview

Fixed in PolyNametag 1.4.0. Update (OneClient: restart the launcher) and remove any test jar.

## PolyNametag: fire covers the nametag of a burning player

Vanilla draws the flames closer to the camera than the name, so they hide it. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## PolyNametag: name tags look dim with ImmediatelyFast

Fixed in PolyNametag 1.5.1. Update (OneClient: restart the launcher).

## PolyNametag: your own name tag shows when the server hides it

Fixed in PolyNametag 1.5.1. Update (OneClient: restart the launcher).

## PolyNametag: your own name tag is missing, or shows your real name while nicked

PolyNametag 1.5.2 fixes your own name tag missing on servers that hide it without drawing their own, and shows your nickname when a server has you nicked. Update (OneClient: restart the launcher).

## DamageTint: small white or yellow dots on the floor (1.8.9)

Seen on Linux with NVIDIA. Cause unknown.

### Solution

Known bug, being fixed. Open a support ticket with your `latest.log` so we can track it.

## ChatTweaks: chat cut off at 100 characters on Hypixel (1.8.9)

1.8.9 limits chat to 100 characters. Hypixel accepts 256. **Extended Chat Length** in ChatTweaks (1.8.9, on by default) allows 256 on Hypixel. Needs ChatTweaks 1.2.7 or newer. Update (OneClient: restart the launcher).

### Kicked when sending a long command (1.8.9)

ChatTweaks 1.2.5 allows commands over 100 characters on every server, but most servers only accept 100 from 1.8.9 and kick you.

Fixed in ChatTweaks 1.2.7. Update (OneClient: restart the launcher).

## Better Screens: no fractional or custom GUI scale (1.8.9)

Better Screens **Container GUI Scale** only takes whole numbers, and vanilla 1.8.9 has no custom GUI scale. Vanilla also caps the scale so the screen stays at least 320x240, so windowed mode can drop 4x to 3x. A **Custom GUI Scale** option (fractional, for example 3.5) is coming in the next Better Screens and OneConfig releases.

On 26.x, **Container GUI Scale** also takes whole numbers only.

## AutoText: macros with Ctrl, Alt or Shift do not fire (1.8.9)

AutoText 0.1.2 checks the wrong key codes for modifier keys. It also happens on 26.3 and newer. Fixed in AutoText 0.1.3. Update (OneClient: restart the launcher).

## AutoText: a quick tap sends nothing, or a click sends twice (26.4)

Keys tapped very quickly can be missed, and a macro on a mouse button can be sent twice.

Known bug. Fixed in the next AutoText update. Restart the launcher once it is out.

## Very Many Players (VMP): slowed for one extra tick after a teleport out of a cobweb

VMP skips the move that clears the cobweb slowdown. Some server anticheats flag this. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## ChatTweaks: FPS drops while dragging chat sliders

Every step of sliders such as Chat Text Size re-wraps the whole saved chat history. FPS is normal again after you let go. Seen on 1.21.11.

Fixed in ChatTweaks 1.2.7. Update (OneClient: restart the launcher).

## PolyZoom: zoom does nothing (1.8.9)

With PolyZoom 1.0.5, the mod can be off while its card in the OneConfig mods list still looks on. The zoom key then does nothing, whatever you bind it to.

Fixed in PolyZoom 1.0.6. Update (OneClient: restart the launcher).

## BetterHurtCam: camera always tilts the same way (1.8.9)

1.8.9 servers do not send the direction of a hit, so the direction-based tilt looks the same as the old one.

Fixed in BetterHurtCam 1.15.4. Update (OneClient: restart the launcher).

## BetterHurtCam: the sword or hand jumps to the side when you are hit (1.8.9)

The hurt camera multiplier is below 0. By default F6 lowers it and F7 raises it, so it is easy to change by accident. Set it back to 1.

## TierTagger: game stuck while launching

TierTagger downloads its tier lists during startup and waits with no time limit. If its server does not answer, the game never gets to the menu.

Fixed in Polydium 1.5.0: the game no longer waits for TierTagger's server. Update (OneClient: restart the launcher).

## ChatTweaks: play a sound when someone says your name

Turn on **Mention Ping**. Needs ChatTweaks 1.2.8 or newer.

## PolyNametag: bars at the edges of name tags with Essential

Seen with the name tag background turned off. Fixed in PolyNametag 1.5.3. Update (OneClient: restart the launcher).

## Quickplay: `/qp` says "Unknown command" (1.8.9)

Quickplay 2.0.8 fails to start on the Java version OneClient uses, so its commands are never added.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## SoundFix: block sounds play almost only in one ear (1.8.9)

SoundFix uses a newer sound library that moves sounds to the left or right much harder than vanilla 1.8.9. It happens even with **Directional Audio** off.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## PolyNametag: your own name tag shows while you are invisible

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## PolyBlur: motion blur does not show on some Intel GPUs

Fixed in PolyBlur 2.2.13. Update (OneClient: restart the launcher).

## ChatTweaks: game freezes for a moment when chat opens (1.8.9)

With a long chat history, opening chat, changing chat settings or switching Chatting's tabs could freeze the game for up to about a second.

Fixed in ChatTweaks 1.2.9 and Chatting 3.2.11. Update both (OneClient: restart the launcher).

## ChatTweaks: image previews are an empty box (1.21.1)

The background covers the image and its text.

Known bug. Fixed in the next ChatTweaks update. Restart the launcher once it is out.

## ChatTweaks: stutter and growing memory use with image previews

Seen most on 1.8.9, where every preview you open stays in memory.

Known bug. Fixed in the next ChatTweaks update. Restart the launcher once it is out.

## OverflowParticles: settings for the Cloud particle do nothing (1.21.1 and newer)

The log also shows "already registered" warnings for `explosion`, `underwater`, `cloud` and `falling_dust`. The warnings are harmless.

Known bug. Fixed in the next OverflowParticles update. Restart the launcher once it is out.

## OverflowParticles: custom color and size do nothing with Sodium (1.21.1)

Known bug. Fixed in the next OverflowParticles update. Restart the launcher once it is out.

## OverflowParticles: hide explosion particles

Turn off **Explosion**, **Poof** and **Gust** in the OverflowParticles settings.

## OverflowParticles: no-clip option does nothing (1.8.9)

Fixed in Polydium 1.5.0 for 1.8.9. OneClient gets it with a bundle update, so restart the launcher to check for it.

## ItemPhysic Lite: memory use grows with dropped items (1.8.9)

Every dropped item leaves a little memory behind, so long sessions use more and more.

Fixed in O-ItemPhysicLite 1.1.3. Update (OneClient: restart the launcher).

## ItemPhysic Lite: its settings page is greyed out (1.8.9)

When the mod is off, the whole page is greyed out, including its own **Toggle mod** switch.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## ItemPhysic Lite: some dropped items float above others (1.8.9)

Seen with a resource pack that makes some dropped items larger.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## wWaypoints: "Disabled on this server: non-vanilla sneak features"

Updating from an older wWaypoints could turn its Extras on by itself. The popup then shows on servers that do not allow them.

wWaypoints 0.9.3 turns Extras off again if you never set it up. Update (OneClient: restart the launcher). You can turn it back on in its settings.

## wWaypoints: "Lost connection to backend" popups

The popups can come back again and again.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## wWaypoints: fixed in 0.9.3

Update (OneClient: restart the launcher).

* **The last world stays in memory after you leave it.**
* **The game freezes when a large group of block waypoints first appears.**
* **Death waypoints disappear before you get back to them.**
* **Worlds or dimensions with similar names share the same waypoints.**
* **Changes to a Shared Folder or Party Folder are lost.**
* **Decimal numbers in chat turn into clickable coordinates.**
* **Its settings close at once when wWaypoints is turned off in OneClient.**

## ChatTweaks: Shift+Enter and timestamp fixes

Fixed in ChatTweaks 1.2.9. Update (OneClient: restart the launcher).

* **Only Show New Timestamps** sometimes hid a timestamp completely.
* The Up key skipped messages sent with Shift+Enter or by clicking a command in chat.
* Shift+Enter in Chatting's search box sent the half-typed message.
* Shift+Enter ignored Chatting's command shortcuts and tab prefixes (1.8.9).

## PolyNametag: your own name tag shows twice with Essential

Happens on servers that draw their own name tags, with Essential's option to show your own name tag on.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Detail Armor Bar: vertical armor list with percentages

This is Detail Armor Bar's own **Durability HUD**. It is not in the OneConfig HUD editor. Move it or turn it off in Detail Armor Bar's settings.

## Detail Armor Bar: durability alerts are gone

PolyPlus 2.7.13 turned them off by default, once for existing players too. To get them back, turn on **Durability Alerts** in Detail Armor Bar's settings.

## Out of memory because of Particle Core's particle limit

The game says it has run out of memory, whatever amount of RAM you give it. The log can show `Java heap space` at `EvictingQueue`. Particle Core reserves memory for its whole particle limit at startup, so a huge limit, such as 2 billion, fills the RAM. The default is 16384.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## PolyBlur: frame blending

Use the **Phosphor** mode. It blends frames together.

## PolyBlur: Unity blur flickers at high FPS (1.8.9)

Some frames are sharp and the next ones are very blurred. It is easiest to see when you circle around something.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## PolyBlur: your player and name tag look jagged in F5 (1.8.9)

It happens in third person with Unity blur while you turn the camera.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Simple Voice Chat asks you to set it up on every join

The chat message comes back until you finish the setup once. Press the key it names and go through the steps.

## Gnetum: chat is gone or the HUD is cut off with a fractional GUI scale

Since Gnetum 4.8.0, HUD parts can be cut off or shifted, and chat can be invisible while it is closed. It happens with a fractional GUI scale such as 3.5, for example from Precise GUI Scale or GUI Slider. Whole numbers are fine. Seen on 1.21.11 to 26.4. The whole HUD can also sit too far to the top left.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Dropped Item Tweaks: static items still move up and down in water

Water moves the item itself, and **Static Dropped Items** only stops the bobbing animation.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## PolyBlur: fixed in 2.2.13 (1.8.9 and 1.21.1)

Update (OneClient: restart the launcher).

* **A resource pack's blur shaders only apply after you resize the window.**
* **FPS drops and video memory fills up when a pack has a broken blur shader.**
* **Motion blur stays off after a broken pack was fixed and reloaded.**
* **Lower FPS with Unity or Hybrid blur because Argentum's Direct Rendering turns off (1.8.9).**
* **Hybrid blur smears the fire and underwater overlays (1.8.9).**

## PolyNametag: your own name tag disappears next to text that contains your name

For example, a hologram that says `Alex99` hid the name tag of `Alex`.

Known bug. Fixed in the next PolyNametag update. Restart the launcher once it is out.

## ChatTweaks: chat history is lost or from the wrong server or account

Messages that arrive right after you join, such as a welcome message, could be cleared. After switching accounts, the same server could show the other account's chat.

Known bug. Fixed in the next ChatTweaks update. Restart the launcher once it is out.

## SoundTweaks: block sounds play twice on Hypixel (1.8.9)

Known bug. Fixed in the next SoundTweaks update. Restart the launcher once it is out.

## Shield Status 4.3.0: lower FPS with a shield in the hotbar or a menu

The log says `Shield Status GUI shields will redraw every frame`. Shield Status 4.3.0 changed its code, so Polydium can no longer reuse the drawn shield icon.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## 3D skin layers stay flat until you restart (26.4)

If a skin fails to load once, 3D Skin Layers does not try again. Restart the game to load it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Change the height of your shield

Open the **Overlay Tweaks** settings and change **Shield Height**.

## TeamColors: the OneConfig menu breaks when you open its settings

The menu jitters or disappears. TeamColors 1.2.5 does not work with OneConfig 1.13.0 yet.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Screencapper: the preview of your last screenshot is in the next one

It happens when you take another screenshot while the preview is still on screen.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## LegacySkinLayers: freeze when you switch worlds

Known bug. Fixed in the next LegacySkinLayers update. Restart the launcher once it is out.

## Can't type `[`, `]` or `@` (1.21.1 and 1.21.11)

On keyboard layouts that need AltGr or Ctrl+Alt for these characters, such as German, they do not show up in chat or text fields. On macOS, nothing typed with Left Option shows up. The bundled Fix Keyboard on Linux mod blocks them, on Windows and macOS too.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Sciophobia: dark patches over name tags and holograms (1.8.9)

With **Force Text Shadow** on, the shadow can cover parts of the letters.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## PolyBlur: the whole view ghosts when you turn underwater or on fire

Happens with Hybrid blur on 1.21.11 and newer.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## PolyNametag: holograms show through NPCs (1.8.9 and 1.21.1)

With the name tag background off, hologram text behind an NPC or player is much easier to see than in vanilla.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## spark shows your Windows user name in chat

When spark cannot upload a profile, it saves a file and prints the full path in chat, for example `C:\Users\<name>\...`. Keep this in mind when you stream or share a screenshot.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Particle Core: "No Culling" hides almost all particles

The option does the opposite of its name. This is a bug in Particle Core.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

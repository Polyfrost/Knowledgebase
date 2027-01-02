---
description: Smaller PolyPlus issues, missing features and settings questions.
---

# Other PolyPlus issues

## "Profiler operation failed unexpectedly" in chat after being AFK

The message shows up when you move after being AFK on a server, even though you did not start spark. PolyPlus runs a quiet spark profile while you are AFK, and stopping it can make spark print this error. It is harmless.

Known bug, being fixed.

## Media card shows the browser icon instead of the song cover (Windows)

With Chrome, the card can keep the Chrome icon for a whole song. The browser sends the title before the cover. Known bug, being fixed.

## HUD editor in the main menu is missing vanilla HUD parts

The lobby and title screen are not a world. Vanilla HUD parts (hotbar, chat, title, boss bar, scoreboard, tab list and so on) are not drawn in the editor there.

### Solution

Open Edit HUD from inside a world to see and move every element. A later OneConfig update shows samples outside a world.

## Settings or resource packs reset after switching game versions

Instances that share one `options.txt` and config can clash. A newer mod version writes settings an older one can't read, and OneConfig then reset the whole file. Vanilla 26.2 also drops packs that are too new from a shared `options.txt`.

### Solution

The full reset is fixed in OneConfig 1.13.0: only the option it can't read uses its default. Update (OneClient: restart the launcher). Vanilla dropping too-new packs is vanilla behaviour: give each version its own settings.

## All settings are back to default after the PC froze or lost power

If the PC stops while the game runs, Windows can leave settings files filled with zeros. The launcher then removes them (`removed zero-filled file left by an unclean shutdown` in its log), and the game starts with default settings.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Settings are back to default after the disk was full

Minecraft rewrites `options.txt` on every start. If the disk is full at that moment, the file can end up empty or cut short, and the next start uses default sound, video and key settings. Nothing about it shows in the log. Other mods and the launcher can lose their settings the same way.

Free up space on the drive first, then set your settings again. The old ones usually can't be brought back.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Closing Customize opens the PolyPlus pause menu instead of the vanilla one

Fixed in PolyPlus 2.6.9. Update (OneClient: restart the launcher).

## Switching accounts fails in Pandora Launcher

Pandora Launcher's instance **Security > Sandbox** setting blocks the game from reading OneClient's account file, so PolyPlus cannot switch or add accounts.

### Solution

Turn off **Sandbox** for that instance in Pandora Launcher, or play through OneClient. A clearer error for this is being added.

## The account switcher says "Signed out" for accounts you have not used for a day

The label is often wrong. It shows as soon as the 24-hour game session ends, even when PolyPlus can still renew it. Switching to the account normally renews it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Tab list columns wider or shifted by the OneClient badge

The badge made the name column wider, which moved custom tab list layouts (for example on CubeCraft and Hoplite).

Fixed in PolyPlus 2.7.7. Update (OneClient: restart the launcher). If the badge does not fit before the name, a smaller one sits on the player head. Since PolyPlus 2.7.8, only servers with custom tab icons or fonts get the small badge.

## Raw Input missing from the Mouse settings page (26.2 and older)

The PolyPlus Mouse settings page did not have the vanilla **Raw Input** toggle.

Fixed in PolyPlus 2.7.7. Update (OneClient: restart the launcher). On 1.8.9 the toggle needs Pylon.

## Options screen gets another OneClient button on every resize

Fixed in PolyPlus 2.7.5. Update (OneClient: restart the launcher).

## Kicked by a server's sign check with Debugify

Fixed in PolyPlus 2.7.7. Update (OneClient: restart the launcher).

## Iris popup comes back and its buttons do nothing

Happens in the lobby: pick **Prefer Vulkan** as the Graphics API, press Apply, then press No on the Iris popup. Leaving the next screen shows the same popup again, and Yes and No are dead. Seen on 26.2.

### Solution

Restart the game to get out of it. Known bug, being fixed. Open a support ticket with your latest.log.

## Cursor on Disconnect leaves the cursor in the middle (Linux)

XWayland ignores cursor moves while the cursor is visible. Seen on 1.21.11.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log.

## No replay button on the V1 main menu (Keyframe, Flashback)

The V1 menu does not show the buttons of replay mods. The lobby has a **Replays** tab.

Known bug. Fixed in the next PolyPlus update. Restart the launcher once it is out.

## Short black screen before Create World opens

The lobby is not drawn for a moment while the game loads the world settings. Harmless. Known bug, being fixed.

## Cooldown box, timers or waypoints from the server (Apollo)

Some servers, such as PvPHQ, send their own cooldowns, timers, waypoints and holograms through Lunar Client's Apollo API. PolyPlus 2.7.8 and newer draw them like Lunar does. An ender pearl cooldown box above the hotbar is one of these. On 1.8.9, waypoints such as a team rally point also need wWaypoints 0.9.3 or newer.

Since PolyPlus 2.7.10, the cooldowns, timers and height limit are HUDs you can move in the HUD editor, and each Apollo feature has its own on/off setting.

Options to hide the cooldown icon, the timer bar, chosen items or the height limit label are being added.

With an Apollo feature turned off, its HUD can still show greyed out in the HUD editor and cannot be deleted (seen on 1.8.9 and 26.4). Known bug, being fixed. Open a support ticket with your latest.log.

Extra lines that a server adds to name tags show in the wrong order, from top to bottom. Known bug, being fixed.

If you hide or delete a server's waypoint in wWaypoints, its beam stays. Known bug, being fixed. Open a support ticket with your latest.log.

## Hit animation wrong after a missed hit (Minemen, PvP Club)

On servers that turn off the miss penalty, the attack cooldown did not reset after a missed hit. Fixed in PolyPlus 2.7.11. Update (OneClient: restart the launcher).

## F3 shows `[hidden]` instead of coordinates

Stream Hider hid your coordinates in F3, the HUD and minimaps, also in singleplayer. Since PolyPlus 2.7.10 it no longer hides the server, your location or chat by default, including on existing installs. Update (OneClient: restart the launcher).

OneConfig profiles still hid them by default. Fixed in PolyPlus 2.7.13. Update (OneClient: restart the launcher). Profiles where you changed Stream Hider's settings stay as they are.

If you still see `[hidden]` after that, open Stream Hider's settings and turn off its coordinate hiding options.

## Server edit screen buttons overlap with Essential

With Essential installed, the resource pack button, "Show to Friends", Done and Cancel overlap on the Edit Server screen.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Dynamic FPS toggles itself after standing still

PolyPlus's AFK detection changes Dynamic FPS's on/off toggle after about 3 minutes without moving.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## New worlds have no villages or other structures

A world made with the default settings on the Create World screen can have structures off, even though the switch shows on. Seen on 26.4.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it. Until then, type a world name before you create the world, which sets structures correctly.

## The media card ignores EvergreenHUD's media sources

If you set **Sources** on EvergreenHUD's Media Player to one app, such as Spotify, the media card in the lobby and pause menu still shows other apps, for example a paused browser video.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Main menu or lobby buttons cannot be clicked where the media card is

EvergreenHUD's media buttons took the clicks while the media card was hidden behind the menu.

Fixed in PolyPlus 2.7.13. Update (OneClient: restart the launcher).

## Main menu breaks after clicking your avatar in the lobby (Debugify)

The log shows `Compose scene for PolyPlusLobbyScreen failed` with a `NullPointerException` in Debugify. Seen on 1.21.11.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A server warns about Debugify

Some servers, such as Minemen, warn about Debugify's gameplay fixes. PolyPlus turns off the MC-231097 and MC-136249 fixes unless you enable gameplay fixes in multiplayer yourself.

## The game window jumps to the front while you are AFK

After about 3 minutes in a world without input, PolyPlus starts a quiet profile and brings the game window to the front.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Settings menu freezes when opening the Resource Packs or Controls section

Opening Resource Packs scans every resource pack at once. With many packs or a slow CPU the game freezes for a few seconds. The Controls page can freeze too, because it checks every keybind for conflicts. Leaving Resource Packs can also freeze for a moment on Windows.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Wrong items, or walking through blocks, after cancelling a server join (1.8.9)

If you cancel a slow join and then join another server, 1.8.9 can finish both. You end up in the second world with the first server's inventory. Joining a second server while the first is still connecting does the same.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it. To get out of it, disconnect and join again.

## Dynamic FOV setting moved (1.8.9)

Since PolyPlus 2.7.13 it is in Argentum Extras' **Camera Effects** settings.

## Small OneClient logo on your head in the tab list (Kolify, 1.8.9)

With some Kolify name styles, the OneClient badge moves onto the player head instead of next to the name.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Server cooldown HUD ignores its font setting

The cooldown HUD always uses the Minecraft font, also when you pick Poppins.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A pack goes to the bottom when you add it during a search

In the Resource Packs settings, a pack you drag to the selected list while a search is active lands under all packs the search hides. Clear the search first, then drag the pack to the right place.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Pause menu buttons show boxes instead of text

Seen on a server with its own resource pack, and with your own packs that replace button names with icons.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The pause menu shows a button with only a dot or symbol (Keyframe)

These are Keyframe's recording buttons under **More**. Their names are missing.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## FOV slider changes nothing until you close the pause menu

Happens with the Spotlight pause menu, which uses its own FOV.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Server cooldown HUD does not show in the HUD editor (26.x)

Happens when you open the HUD editor from the title screen before you joined any world.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The pause menu shows too few players on a server

It counts the players in your tab list. On networks, and on servers that hide part of the list, that is less than the server's real player count.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Hide the server address

Minecraft has an option for this, `hideServerAddress`, but no button. PolyPlus already follows it. Close the game, set `hideServerAddress:true` in the instance's `options.txt`, and start the game again. A switch in OneClient's settings is being added.

## Settings pages feel slow on a weak PC

The page is drawn again more often than needed, most of all in Video Settings.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Turn off the OneClient badge next to names

Turn off **PolyPlus User Indicators** in the PolyPlus settings. It is one switch for both name tags and the tab list.

## The OneClient badge shows in the tab list but not above players

Some servers hide the normal name tag and draw their own above the player, so PolyPlus does not find it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## "You are banned from playing online" without a reason or time

Mojang has banned the account from online play. This is not a OneClient ban. Joining from the OneClient menus on 1.21.1 and newer only shows the short message. Sign in at minecraft.net to see the details.

Showing the reason and the time left in game is being added.

## A superflat world with no layers still has ground (1.8.9)

If you remove every layer in Customize Superflat, or pick Bottomless Pit and remove its layers, you get a normal flat world. A **The Void** preset is being added too.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Get a sound instead of a popup for party invites

Party invites always show a Join/Decline popup for now. A setting to get a sound instead, or both, is being added.

## Settings window looks too big on a small screen

On a 1366x768 screen, text and rows in the in-game settings window are too large, so only a few fit. The server list, world list and resource pack windows have the same problem.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The sign editor opens with the pause menu camera

You press Esc right after you place or click a sign. The sign editor then opens on top of the Spotlight pause menu, and the camera keeps looking at your player.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Hide message text in chat popups

PolyPlus always shows the text of a new message in the popup. A setting that only shows who wrote to you is being made.

---
description: How to record, edit and export replays with Keyframe, turn off its clip popups and recording, and known issues.
---

# Keyframe

Keyframe is Polyfrost's own recording and replay mod. It isn't part of PolyPlus, and it isn't Flashback or ReplayMod. Its settings are in OneConfig: press Right Shift and open Keyframe.

Keyframe records your game so you can edit it and export videos without leaving Minecraft. It ships in OneClient's Utility bundle on every supported version since December 25, 2026. If you don't have it, restart the launcher and check that the mod is on.

It replaces Flashback in OneClient's bundles. You can still add Flashback yourself.

## Record

* Press **F9** to start or stop, or use the buttons in the pause menu.
* The recording keeps going when you switch servers.
* Press **F8** to save the last few seconds as a clip, even when you are not recording (Shadow Replay). Press it twice to save twice as much.

You can change the keys in the settings.

## Turn off the "Save the combo?" popup

Keyframe watches for highlights and offers a clip of them. Press Y to save it or N to skip it. If you do nothing, the popup closes and no clip is saved.

To stop the popups, open Keyframe's settings, go to **Shadow Replay > Highlights** and turn off **Clip combos** and **Clip kills** (this also covers final kills). **Clip bed breaks** is off by default. Since Keyframe 1.0.2 the popup also has a **Don't show again** button for that kind of clip. Update (OneClient: restart the launcher).

Want the clips but not the popups? Turn on **Save highlights automatically** in the same place (Keyframe 1.1.0 and newer). It saves clips of the kinds you have turned on without asking.

To get fewer combo popups instead, raise **Combo hits** in the same place. The default is 5 hits in a row.

## Turn off background recording

Shadow Replay keeps the last few seconds of gameplay so they can be saved as a clip with F8. Turn off **Shadow Replay** in Keyframe's settings to stop it. This also stops the highlight popups.

## It records, but no "Recording" shows on screen

The Recording HUD is probably turned off. Open OneConfig and turn on the **Recording HUD** card in the mods list. The recording itself still works without it.

## Pressing the record key does nothing

If you turned Keyframe on while already in a world, leave and join again. It can only start recording in a world you joined with the mod on.

## Open, edit and export a recording

1. On the main menu, open the **Replays** tab next to Singleplayer and Multiplayer (or **Edit** on the vanilla title screen). No **Replays** tab? Restart the launcher to update PolyPlus.
2. Open the recording.
3. Go to the **Export** tab and export. You get a normal video file, MP4 by default.

Press `?` in the editor to see every shortcut.

## A recording or clip does not open on my PC (`.pbrm`)

`.pbrm` files are Keyframe recordings, not videos, so Windows and macOS can't play them. Open them in the game and export them as shown above.

## No Edit button on the V1 main menu

Keyframe's **Edit** button only shows on the vanilla title screen, and the V1 menu does not show replay buttons yet. Use the **Replays** tab in the lobby.

Known bug. Fixed in the next PolyPlus update. Restart the launcher once it is out.

## "Save the kill" or "Save the combo" prompts show with Keyframe turned off

Turning Keyframe off in OneConfig's mods list did not stop its clip prompts.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## Crash when a replay shows the Controls search (Controlling)

`StackOverflowError` in `AutoCompletingEditBox$DelegatingConsumers` while playing a recording in which you searched in the Key Binds screen. Seen with the bundled Controlling and Searchables.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## Opening a clip ends with "The server sent an invalid packet"

The log shows `referenced unrecognized signature id`, sometimes followed by `Could not replay frame at tick ...` with `ClosedChannelException`. A clip that starts in the middle of a session does not have the older signed chat messages it refers to. Seen on 1.21.11 and 26.4.1.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

Leaving the server when you open a recording or clip is normal.

## The editor is very slow with a long recording

With long recordings, such as an hour, the editor can freeze when you open them, add a clip to the timeline or click on the timeline. Jumping a few minutes ahead can take up to a minute. Keyframe reads the whole file several times while the game waits.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## A server's resource pack stays on after closing a replay

Closing a replay at a point where no player is loaded, such as its main menu part, can leave the recorded server's pack on, also in singleplayer. Joining and leaving a world clears it.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## A map's own resource pack is missing in the replay (1.21.1 and newer)

A singleplayer map that comes with its own resource pack plays back with the normal textures and models. Recordings made before the fix will stay without the pack.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The picture is cropped while exporting (1.8.9)

While exporting on 1.8.9, the preview is drawn at the export size, so it looks zoomed in and cut off in a smaller window. The exported video is normal.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## The export status text is very large

With a resource pack that has a high-resolution font, the status box during an export is about twice as wide as normal. The exported video is not affected.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Zoom does not show in the replay (1.8.9)

On 1.8.9 Keyframe did not record the zoom from PolyZoom, so the replay and the exported video show the normal view.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher). Recordings made before that update do not contain the zoom.

## HUD stays in the video with Show HUD off, or the hotbar is off center in the preview

Happens since OneConfig 1.13.0.

* **With Show HUD off, OneConfig HUDs such as VanillaHUD's hearts and hotbar stay in the exported video:** fixed in Keyframe 1.1.0.
* **In the preview, the hotbar, hearts and food sit too high and too far left:** fixed in Keyframe 1.1.0. Their position in the exported video was always right.

Update (OneClient: restart the launcher). If a server's sidebar is still out of line with its background in the preview, open a support ticket with your latest.log.

## Old scoreboard text stays on screen in free camera

Seen with VanillaHUD on servers whose scoreboard uses a custom font. The text stays after the rest of the HUD is hidden.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The last frames of an exported clip jump back and forth

It happened when the world took a while to load. The start of the clip could be missing too.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## The exported video is fully green (old Intel graphics)

Seen on an Intel HD 2500.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## An old title or item name shows at the start of a clip

If a title, action bar message or held item name was on screen earlier in the recording, it can show again at the start of the clip and in the exported video.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Old effects, boss bars or players show for a whole clip

Potion effects, boss bars, teams and tab list players from when you joined the server can stay for the whole clip. Clips you already saved will be right too once this is fixed.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The crosshair is off center in the editor preview

Seen with PolyCrosshair, and with Redy Crosshair's **True center** position. It is easiest to see when the export has another shape than your window, such as a vertical 9:16 video. The crosshair uses the size of the whole window, not of the preview.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## `Could not install ffmpeg (request timed out)`

Keyframe downloads ffmpeg to export videos. On a slow connection the download can run out of time. If the connection breaks partway, the install fails too and the next try starts from zero.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it. Until then, you can install ffmpeg yourself and set its path in the Export tab under **More settings**.

## Keyframe settings go back after closing a replay

If the recording contains changes to Keyframe's own settings, closing the replay undoes what you changed while it was open, such as the export size, frame rate or ffmpeg path.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Editor shortcuts do not match my keyboard (AZERTY)

The recording keys can be changed in Keyframe's settings. The editor's own shortcuts are fixed and follow the US layout, so on AZERTY they are on other keys than the ones shown.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Where are my recordings and clips?

Recordings are in `keyframe/recordings` and clips are in `keyframe/clips` in the instance folder. The **Open folder** button on the Replays page opens the recordings folder only. A recording is finished when you leave the world, so its file is incomplete until then.

## Where are my exported videos?

In `keyframe/exports` in the instance folder. The folder button in the editor's top bar opens it. You can pick another output folder in the Export tab under **More settings**.

## F9 opens a profiler overlay instead of recording

PolyCompose's profiler overlay used F9 in older versions. Fixed in PolyCompose 3.3.0. Update (OneClient: restart the launcher).

## Freeze every 5 minutes while recording

Much shorter since Keyframe 1.0.1. Update (OneClient: restart the launcher).

A smaller spike every 5 minutes can remain when your chat history is long, because Keyframe saves the whole chat again each time. Known bug, being fixed.

Still seeing lag spikes with Keyframe? Open a support ticket with your latest.log and a spark profile taken while it lags.

## Log: `Unsupported font description type` (1.21.11 and newer)

A player name in the tab list has an icon in it, and another mod changed that name. Keyframe then cannot save the full world state in the recording. Old chat messages with icons can also lose their colors and icons in the replay.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Kills on some servers do not offer a clip

Keyframe reads the kill message in chat. It misses messages written in small capital letters, and messages that only say a player died. Kills with end crystals or respawn anchors are not counted either.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A very fast inventory swap does not show in the video

If you open and close the inventory within one game tick, for example to move a totem to your offhand, the replay and the exported video never show the inventory. Seen on 1.21.11.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Another program reads the wrong frame rate from an exported video

At some export frame rates, such as 144, 360 or 480 FPS, the file can report double the real rate or more. The frames themselves are right, but a program that trusts that number, such as a blur tool, can repeat frames.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Several clips show up merged on one timeline

**Watch** adds the clip to the project you had open last. Shadow Replay clips from one session also share one file, so the Replays page lists them as one entry and opens all of them. Separate entries are being added.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Server resource packs reload every time you switch clips

Keyframe unloads and loads the recorded server's packs for every clip, even when both clips use the same ones.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The preview plays in slow motion

Below 20 FPS the preview cannot keep up, so 4x and 8x can look like 1x.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The boat jumps ahead and snaps back in the preview

It happens at low FPS. The exported video is fine.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The editor opens by itself after a replay failed

It can open when you join a server later.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## Play does nothing after a replay failed

Move the playhead on the timeline to load the replay again.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## Closing the Mods page does not return to the editor

If no replay is loaded, you end up in the lobby or on the main menu instead.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## Block breaking sounds are missing in the replay (1.21.1 to 26.2)

The hit sounds while mining a block are not played.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Dragging on the timeline skips frames

A fast drag jumps straight to the cursor instead of playing up to it. Dragging backward only shows about 4 pictures per second. Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

One drag also stops at the end of a clip. Let go and drag again to go on in the next clip. This is being fixed too. The preview can also turn black for a moment when it switches clips.

When you drag forward, the preview could also stay on one picture until you slow down or let go. That part is fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## An expired "Save the kill?" popup still shows

Its **Save** button does nothing. If you accept an offer from the last world after you joined another one, the clip can show the wrong moment.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## No Blur+ blur in the editor preview

Menus in a replay have no blur behind them in the preview.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A clip you just saved cannot be opened

It can happen right after you leave a world. Keyframe lists the full recording while it is still being cut into clips. The clip itself is not lost: close the editor and open it again.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The game crashed when an export ended while minimized

Fixed in Keyframe 1.0.2. Update (OneClient: restart the launcher).

## Terrain is missing at the start of an exported video

Seen on slow CPUs. Keyframe can save the first frames before all chunks are built.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The game crashes when you export without a sound device (1.8.9)

It happens when the PC has no speakers, headphones or other sound output.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The loading screen stays after you close a replay (1.21.1 and newer)

It can happen when you close the replay while resource packs are still loading, for example a server pack. Joining a server can also load forever after that. Restart the game to get out of it.

Fixed in Keyframe 1.1.0. Update (OneClient: restart the launcher).

## The game freezes when you close it after a long recording

If you saved clips during the recording, Keyframe goes through the whole file again before the game can close. The longer the recording, the longer it takes. Let it finish instead of ending the game.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Voices are missing for 2 seconds in the editor

It happens after you open a clip or go back on the timeline. The exported video has the voices.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Your own voice is quiet in the preview

The preview plays your own voice quieter than the exported video does. The **Master Volume** and **Voice/Speech** sliders also change the preview but not the export. The **Microphone** track is the raw recording of your default microphone, so it stays quiet if the microphone is quiet.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The editor says a project or settings file is damaged

Since Keyframe 1.1.0, a file that cannot be read is moved next to the original with `.damaged` at the end of its name, instead of being overwritten. The editor shows where it is. Keep the file and open a support ticket if you need what was in it.

## A replay keeps loading forever

If the start of a recording cannot be read, the preview never loads. The replay also stays active when you join a world after that, and can move you around. Restart the game to get out of it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Resize the editor panels or watch the preview fullscreen

Both are being added.

## Save every clip as its own video

The export joins all clips on the timeline into one video. An option to export them separately is being added.

## Record Discord audio

Keyframe records the game's sound, and your microphone if you turn that on in its settings. It does not record Discord. Use OBS to record both.

## Things that look wrong in a replay

* **The Shift preview of a shulker box does not show.** Other things in a menu that need Shift, Ctrl or Alt also follow your keyboard instead of the recording.
* **Potion effect timers stay at 0.**
* **A sound still plays after you pause.**
* **Shield Status colors do not show.**
* **One hit sounds like two with Better Hitreg.**

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A server's loading screen shows in a clip

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The game freezes when you delete a clip

After you press Delete, the editor can stay frozen for 10 seconds or more. Seen on 1.21.11 on an old PC.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Name & Skin Changer names are missing in a replay

Replays show the real names and skins. Name & Skin Changer forgets its changes when you leave the world, and it does not save them in the recording. This needs an update of that mod.

## Placed blocks and key presses show late in a replay

Placed and broken blocks can show 1 or 2 frames late in an exported video. Key presses in EvergreenHUD's Keystrokes can be up to a tick late, and a key can look stuck if you hid Keystrokes while recording.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it. The Keystrokes part will need a new recording.

## Keyframe keys work while you type in Essential, on a sign or in a book

Typing the letter of your clip key saves a clip. The recipe book search has the same problem.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The editor shrinks when a replay shows Essential's friends menu (1.21.11)

Essential uses its own GUI scale, and the whole editor takes it over.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

The replay opens the real Essential menu, so it can show the chats you have now instead of the recorded ones. Check your video for private messages before you share it.

## Fixed in Keyframe 1.1.0

Update (OneClient: restart the launcher).

* **Exports of clips that start partway into a recording are out of sync.**
* **The end of a clip shakes in an exported video.** Export the video again after you update.
* **A server resource pack that was removed during the recording stays on when you watch it back.** Custom models from server plugins such as Nexo can also be missing.
* **Editor shortcuts trigger while you type, for example when you rename a project.**
* **Long descriptions and tooltips in the editor are cut off.**
* **The world flickers behind the editor while thumbnails load (1.8.9).**
* **Simple Voice Chat's disconnected icon shows the whole time in replays and exported videos.**
* **BetterF3's debug screen does not show in the preview.** The normal F3 screen is also missing on 1.21.1 and 1.8.9.
* **Memory use grows the longer you play with Keyframe on.**
* **Right-clicking the timeline does nothing.** It opens a menu now, and dragging with the middle mouse button moves the timeline.
* **An export contains old footage after an earlier export failed.**
* **Recordings made on 1.21.11 have no timeline thumbnails.**
* **Deleting a clip from a partly damaged recording deletes everything after the damaged spot.**
* **Some sounds stop when the preview moves to the next clip (1.21.11 to 26.3).**
* **The game crashes when a part of an export is deleted before the export is done.**
* **PolyBlur's motion blur is missing for a moment in an export, or has the wrong strength (1.8.9).**
* **Animated BetterCloaks capes play at the wrong speed in exports.**
* **Option screens in a replay show your current settings instead of the recorded ones (1.8.9).** Key binds and older recordings still show your current settings.

## Fixed in Keyframe 1.0.2

Update (OneClient: restart the launcher).

* **Mobs are slightly out of place after skipping around a long recording (1.21.11 and newer).**
* **A clip is lost when the game lags while Shadow Replay saves it.**
* **The game sometimes freezes for up to 30 seconds when leaving a world.**

---
description: How to record, edit and export replays with Keyframe, and known issues.
---

# Keyframe

Keyframe records your game so you can edit it and export videos without leaving Minecraft. It ships in OneClient's Utility bundle on every supported version since December 25, 2026. If you don't have it, restart the launcher and check that the mod is on.

It replaces Flashback in OneClient's bundles. You can still add Flashback yourself.

## Record

* Press **F9** to start or stop, or use the buttons in the pause menu.
* The recording keeps going when you switch servers.
* Press **F8** to save the last few seconds as a clip, even when you are not recording (Shadow Replay). Press it twice to save twice as much.

You can change the keys in the settings.

## Open, edit and export a recording

1. On the main menu, open the **Replays** tab next to Singleplayer and Multiplayer (or **Edit** on the vanilla title screen). No **Replays** tab? Restart the launcher to update PolyPlus.
2. Open the recording.
3. Go to the **Export** tab and export. You get a normal video file, MP4 by default.

Press `?` in the editor to see every shortcut.

## A recording or clip does not open on my PC (`.pbrm`)

`.pbrm` files are Keyframe recordings, not videos, so Windows and macOS can't play them. Open them in the game and export them as shown above.

## No Edit button on the V1 main menu

Keyframe's **Edit** button only shows on the vanilla title screen, and the V1 menu does not show replay buttons yet. Use the **Replays** tab in the lobby.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## "Save the kill" or "Save the combo" prompts show with Keyframe turned off

Turning Keyframe off in OneConfig's mods list does not stop its clip prompts.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Where are my exported videos?

In `keyframe/exports` in the instance folder. The folder button in the editor's top bar opens it. You can pick another output folder in the Export tab under **More settings**.

## F9 opens a profiler overlay instead of recording

PolyCompose's profiler overlay used F9 in older versions. Fixed in PolyCompose 3.3.0. Update (OneClient: restart the launcher).

## Freeze every 5 minutes while recording

Much shorter since Keyframe 1.0.1. Update (OneClient: restart the launcher).

Still seeing lag spikes with Keyframe? Open a support ticket with your latest.log and a spark profile taken while it lags.

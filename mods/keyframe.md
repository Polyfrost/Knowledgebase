---
description: How to open and export Keyframe replays, turn off its clip popups and recording, and where its keys are.
---

# Keyframe

Keyframe is Polyfrost's own recording and replay mod. It ships with OneClient. It isn't part of PolyPlus, and it isn't Flashback or ReplayMod. Its settings are in OneConfig: press Right Shift and open Keyframe.

## Turn off the "Save the combo?" popup

Keyframe watches for highlights and offers a clip of them. Press Y to save it or N to skip it.

To stop the popups, open Keyframe's settings, go to **Shadow Replay > Highlights** and turn off **Clip combos** and **Clip kills**. **Clip bed breaks** is off by default.

To get fewer combo popups instead, raise **Combo hits** in the same place. The default is 5 hits in a row.

## Turn off background recording

Shadow Replay keeps the last few seconds of gameplay so they can be saved as a clip with F8. Turn off **Shadow Replay** in Keyframe's settings to stop it. This also stops the highlight popups.

## Start or stop a recording

Press F9, or use the buttons next to the pause menu.

## Open a recording or clip and get a video

1. In OneClient's lobby, open the **Replays** tab on the **Play** page.
2. Pick the recording or clip and press **Watch**. The editor opens the project you last had open and adds the replay to the end, or jumps to it if it is already there.
3. If the timeline has other clips you don't want in the video, press **+** next to the project name to start a new project. Then double-click the replay in the library to add it.
4. Go to the **Export** tab and press **Export video**. It exports the whole timeline, or only the export range if you set one (Shift+I and Shift+O, or right-click the time ruler above the clips). You get an MP4 by default.

On the vanilla title screen, press **Edit** in the top left instead. If the timeline already has clips, do step 3. Otherwise double-click the recording or clip, or press its **+**, to add it. Then do step 4.

No **Replays** tab? It needs PolyPlus 2.7.13 or newer. Update (OneClient: restart the launcher).

The OneClient v1 main menu gets a replay button in the next PolyPlus update after 2.8.1. Until then, set **Main Menu** to **Lobby** under OneConfig > Main Menu (OneClient) to open your replays.

## A `.pbrm` file does not open on my PC

`.pbrm` files are replays, not videos, so no video player can open them. Open them in the game and export them as shown above.

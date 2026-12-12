---
description: Problems with the PolyPlus lobby and main menu, and lobby behaviour that is intended.
---

# Lobby and main menu

Most lobby bugs are fixed in newer releases. Restart the OneClient launcher first so every mod updates.

## Lobby shows no menu UI or stays blank

Outdated mods. The lobby needs current PolyPlus, OneConfig and PolyCompose.

### Solution

Update every mod in the instance. In OneClient, restart the launcher to pull updates.

## Lobby falls back to the vanilla menu or never loads with Dynamic FPS

Log line: `Scene never started`

Dynamic FPS draws no frames while the game is minimized. If you minimize the game during startup, the lobby gives up waiting and shows the vanilla menu until the next launch.

### Workaround

Do not minimize the game while it starts, or restart the game. A PolyPlus fix is confirmed and ships in a PolyPlus update.

## Stuck on the blue PolyPlus startup screen, game freezes

Dynamic FPS's "run garbage collector on state change" option, together with PolyPlus's Dynamic FPS support, runs a full garbage collection on every PolyPlus screen change. Large heaps make each one slow. Seen on 26.3.

### Solution

A PolyPlus fix is in progress. Open a support ticket with your `latest.log` so we can track it.

Temporary, until the fix ships, do one of these:

* Turn off the Dynamic FPS "run garbage collector" option.
* Make a new instance with the same mods, so it starts with fresh configs.

## Lobby shows grey untextured blocks and a black sky with shaders

Voxy is installed and the shader pack supports Voxy (for example Solas or Complementary). Voxy has no renderer in the lobby, so the pack reads empty Voxy data and paints the terrain grey. The same conflict can also make the lobby fall back to the vanilla menu.

### Solution

Known incompatibility. Fixed in the next PolyPlus update. Restart the launcher once it is out.

## Title screen shows only the blurred background, or a blue tint and a blurred box

Impact Frames skips drawing the GUI on screens that cannot be closed with Esc. The PolyPlus title screen and lobby are such screens.

### Solution

A PolyPlus compatibility fix is in progress. Open a support ticket with your `latest.log` so we can track it. Temporary, until the fix ships: remove Impact Frames.

## Lobby drawn in one corner or only part of the window, or heavy stutter

The third-party RenderScale mod resizes the render targets. That breaks the lobby size and stalls slow integrated GPUs.

### Solution

Known incompatibility, being looked at. Open a support ticket with your `latest.log` (and a spark profile for stutter) so we can track it.

## Main menu breaks with Controlify

The PolyPlus menu does not fully support controller input.

### Solution

Known incompatibility, being looked at. Open a support ticket with your `latest.log` so we can track it.

## Lobby softlocks after pressing Back on the multiplayer page (Essential)

Error: `The UI failed to start`

The lobby copied Essential's own Back and Refresh buttons. Back re-opened the lobby in the middle of the click. Seen on 1.21.11.

### Solution

Known bug. Fixed in the next PolyPlus and PolyCompose updates. Restart the launcher once they are out.

## Discover button greyed out in the lobby (Essential)

The lobby copied the inactive state of Essential's Discover tab. That tab stays selected after you use it, even across restarts.

### Solution

Fixed in an upcoming PolyPlus release. Until then, open the vanilla multiplayer list and pick Favorites or Friends. That turns the button back on.

## "More" (three dots) button flickers the screen, no menu opens

Opening the menu focused the game window. On Windows, raising a window in exclusive fullscreen flickers and drops the popup.

### Solution

Fixed in PolyCompose 3.1.1. Update (OneClient: restart the launcher).

## Main menu washed out with Gamma Utils or fullbright

The lobby is a real world lit like any other, so very high gamma (for example Gamma Utils at 1500%) brightens it too. Seen on 1.21.11 and 26.x.

### Solution

Fixed in the PolyPlus release after 2.5.4. The lobby now ignores gamma and night vision. Fullbright still works in worlds. Update (OneClient: restart the launcher).

## Lobby "Real time" mode still bright after sunset

Real time mode assumed sunrise at 6:00 and sunset at 18:00 all year.

### Solution

A fix that uses the real sun times is confirmed and ships in a PolyPlus update.

## Lobby freezes

### Solution

Fixed in PolyPlus 2.5.4. Update (OneClient: restart the launcher).

## Lobby error with a creaking heart

A lobby error shows up in the log.

### Solution

Fixed in PolyPlus 2.5.1. Update (OneClient: restart the launcher).

## Flashback "Save Replay" or recovery prompt does not show

Flashback only opens its prompts over vanilla menus. The OneClient lobby replaces those menus. Affects 1.21.x and 26.x.

### Solution

Fixed in PolyPlus 2.6.1. The prompt now opens over the lobby. Update (OneClient: restart the launcher).

## 1.8.9 main menu missing after switching from a newer version

Cause unknown. Seen after switching between a 26.3 and a 1.8.9 instance.

### Workaround

Reinstall the 1.8.9 instance.

## Intended behaviour

These are not bugs.

### Ground looks curved like a dome

The lobby is drawn as a small globe on purpose. It does not affect FPS in worlds.

### Lobby looks blurry or out of focus

The lobby uses distance fog and depth of field on purpose. Newer PolyPlus versions have **Distance Fog** and **Depth of Field** toggles under OneConfig > Lobby (OneClient). Turn them off if the fog is too heavy.

### Screen flashes white when joining or cancelling a server join

The lobby uses a short white fade (about 0.3 seconds) when moving to and from the connect screen. If the screen stays white much longer, report it.

### Lobby music keeps playing when the game is minimized or alt-tabbed

Muting is opt-in. Open the OneConfig menu, go to Lobby (OneClient), and turn on **Mute When Unfocused**. It stays on once set.

### Game closes instantly when pressing X

The lobby setting **Quit Without Asking** is on. This is the "Don't ask again" box on the quit popup. Turn it off in the PolyPlus lobby settings to get the confirmation back.

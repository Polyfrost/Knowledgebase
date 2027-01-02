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

## Vanilla menu instead of the lobby after watching a Keyframe replay

Log line: `The lobby can't run because no scene could be loaded`

A replay that shows the main menu can make the lobby load at the wrong moment. The lobby then stays off until you restart the game. Seen on 26.4.1.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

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

Fixed in PolyPlus 2.6.4. Update (OneClient: restart the launcher).

## Title screen shows only the blurred background, or a blue tint and a blurred box

Impact Frames skips drawing the GUI on screens that cannot be closed with Esc. The PolyPlus title screen and lobby are such screens.

### Solution

A PolyPlus compatibility fix is in progress. Open a support ticket with your `latest.log` so we can track it. Temporary, until the fix ships: remove Impact Frames.

## Lobby drawn in one corner or only part of the window, or heavy stutter

The third-party RenderScale mod resizes the render targets. That breaks the lobby size and stalls slow integrated GPUs. With RenderScale 1.3.6 and older, the lobby is also drawn at your lower render scale and looks blurry.

### Solution

Known incompatibility, being looked at. Open a support ticket with your `latest.log` (and a spark profile for stutter) so we can track it.

## Controller does not work in the OneClient menus (Controlify)

On 26.1 to 26.4, a controller works in Minecraft's own menus but not in OneClient's menus. OneClient ships Controlify 4, and PolyCompose 3.3.0 only supports Controlify 3.

### Solution

Known bug. Fixed in the next PolyCompose update. Restart the launcher once it is out.

## Lobby softlocks after pressing Back on the multiplayer page (Essential)

Error: `The UI failed to start`

The lobby copied Essential's own Back and Refresh buttons. Back re-opened the lobby in the middle of the click. Seen on 1.21.11.

### Solution

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Discover button greyed out in the lobby (Essential)

The lobby copied the inactive state of Essential's Discover tab. That tab stays selected after you use it, even across restarts.

### Solution

Fixed in an upcoming PolyPlus release. Until then, open the vanilla multiplayer list and pick Favorites or Friends. That turns the button back on.

## Lobby "Real time" mode still bright after sunset

Real time mode assumed sunrise at 6:00 and sunset at 18:00 all year.

### Solution

A fix that uses the real sun times is confirmed and ships in a PolyPlus update.

## 1.8.9 main menu missing after switching from a newer version

Cause unknown. Seen after switching between a 26.3 and a 1.8.9 instance.

### Workaround

Reinstall the 1.8.9 instance.

## The lobby shows an older server instead of the last one

In **Automatic** mode this can happen when you switch servers without going back to the lobby in between, for example with the Server List button in the pause menu.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Turn off the lanterns, presents, tree or cats in the lobby

Options for these are being added.

## An empty blurred box stays in the lobby

It can stay after a menu had an error. Restart the game to clear it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The lobby has no terrain or players with Reduced Motion on (1.8.9)

OverflowAnimations can give a wrong camera height for the first frame. The lobby camera stands still with Reduced Motion on, so the terrain never loads.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Dark screen with a loading bar after leaving a server with a resource pack (1.21.1 and newer)

Leaving the server unloads its pack, so the game reloads resources before the lobby shows.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Clicks do nothing on the "problematic mods detected" popup

While the lobby still loads, the popup can already show but the startup screen takes the clicks. This is most visible on slow PCs. Wait until the lobby has loaded, then click again.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The lobby's Wave reveal does not play (26.2 and 26.3)

The log says `the terrain shader never got the wave's time`. It happens with Sodium 0.9.4.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Name tags in the lobby lag behind the player

The name tag moves 20 times a second, while the player moves smoothly.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Intended behaviour

These are not bugs.

### Dark gray main menu for some seconds at startup

The lobby is still loading. On a slow PC this can take about 20 seconds.

### Ground looks curved like a dome

The lobby is drawn as a small globe on purpose. It does not affect FPS in worlds.

### Lobby looks blurry or out of focus

The lobby uses distance fog and depth of field on purpose. Newer PolyPlus versions have **Distance Fog** and **Depth of Field** toggles under OneConfig > Lobby (OneClient). Turn them off if the fog is too heavy.

### Screen flashes white when joining or cancelling a server join

The lobby uses a short white fade (about 0.3 seconds) when moving to and from the connect screen. If the screen stays white much longer, report it.

### Lobby music keeps playing when the game is minimized or alt-tabbed

Since PolyPlus 2.8.1 the music always fades out when you click into another window, and the **Mute When Unfocused** setting is gone. Update (OneClient: restart the launcher).

### Game closes instantly when pressing X

The lobby setting **Quit Without Asking** is on. This is the "Don't ask again" box on the quit popup. Turn it off in the PolyPlus lobby settings to get the confirmation back.

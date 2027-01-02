---
description: Answers for common OneConfig menu, keybind and HUD questions.
---

# Menu, keybinds and HUDs

## The OneConfig menu does not open

The menu key is **Right Shift**.

### Solution

* Press Right Shift in game.
* On the title screen the key works since OneConfig 1.13.0. Before that, open a world first.
* If nothing opens, make sure all bundled mods are turned on in the launcher's mods tab, then restart.
* Custom instances without OneConfig have no menu. Install OneConfig there, or create a new OneClient instance. The main menu lobby comes from PolyPlus, so install that too if you want the lobby.
* A fresh install made while bundles were down can be missing these mods. Create a new instance.

## The OneConfig key opens the HUD editor instead of closing the menu

This is intended. Pressing the OneConfig key while the menu is open opens the HUD editor.

### Solution

Turn on **Keybind Closes GUI** in OneConfig settings to make the key close the menu instead.

## Go back from the HUD editor to the mods menu

Press the OneConfig key again (Right Shift by default).

## Right Shift opens the OverflowAnimations page

OverflowAnimations has its own **Open Mod Configuration** keybind, and it is set to Right Shift too. Open OneConfig > Keybinds, find Right Shift and clear or change the OverflowAnimations bind.

## HUD keybinds missing from the keybind menu

HUD keybinds, such as HUD visibility or media previous, pause and next, are not listed in the keybind menu. Known bug, being fixed.

## Do combo (multi-key) keybinds work?

Yes. Hold the keys together while setting the keybind.

## Reset a HUD's position

Open the HUD editor, hover the HUD and press `Ctrl+R`.

## A HUD disappears when chat is open

That HUD has **Show in Chat** turned off. Turn it on for that HUD.

## Hearts and armor draw over chat

OneConfig drew all HUDs, including VanillaHUD hearts and armor, after vanilla chat. Disabling Gnetum does not change this.

### Solution

Fixed in OneConfig 1.11.3 with VanillaHUD 3.5.25: hearts and armor now draw under chat. Update (OneClient: restart the launcher). Remove any hand-added OneConfig or VanillaHUD test jars.

## HUD drawn over the tab list or chat with Gnetum

Gnetum's cached HUD and the OneConfig HUD layer drew in the wrong order. Fixed in OneConfig 1.10.0. Update (OneClient: restart the launcher).

If it still happens, for example on 1.21.1, open a support ticket with your latest.log.

## HUD drawn behind the Mods button

OneConfig draw order bug.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Text HUD background misaligned or HUD position drifts

OneConfig text HUD alignment bug, seen on 26.3.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## HUD editor shortcuts use the wrong key on AZERTY

Undo and the other HUD editor shortcuts follow the QWERTY key position, not the letter on your keyboard. Up to 26.2, Ctrl shortcuts in text fields do the same, so Ctrl + A does nothing on AZERTY. Known bug, being fixed.

## The same HUD layout shows on 1.8.9 and 26.x

OneClient instances share one `.minecraft` folder by default, so OneConfig configs and HUDs are shared.

### Solution

In the launcher, open instance settings > **Game Directory** and pick **Dedicated** (or a separate shared folder). That version then gets its own configs and HUDs.

## The OneConfig window is bigger with Poppins than with the Minecraft font

This is intended. The Minecraft font snaps the UI to pixel-crisp sizes, which rounds the window down.

### Solution

To get the smaller size with Poppins, lower **Themes > GUI > UI Scale** to about 85.

## Emote wheel glass looks square

The wheel uses the theme's corner shape, so it turns square with Square or Soft corners.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## F3 debug screen draws over the OneConfig menu

Seen on 1.8.9 and 1.21.1. Fixed in PolyCompose 3.2.0. Update (OneClient: restart the launcher).

## Short freeze the first time you open the OneConfig menu

The game builds the whole menu on the first open. Opening it again is faster.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Scrolling the OneConfig mods menu lags

Scrolling got faster in PolyCompose 3.2.1. Update (OneClient: restart the launcher). Still laggy, mostly on integrated GPUs? Known bug, being worked on. Open a support ticket with your latest.log and a spark profile taken while scrolling.

## Lower FPS while the mods menu is open

OneConfig and VanillaHUD redraw all HUDs from scratch every frame while the menu is open.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A mod's settings do not open from the HUD editor (1.21.1 and newer)

This happens with some mods that OneConfig lists through Mod Menu. Open the mod's page from the OneConfig mods list instead.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A mod does not show up in Mod Menu

The mod has no config screen, so there is nothing to list. This is not a bug. A mod only shows a config entry in Mod Menu if it ships a config screen.

## Flashback recording never starts

The record button closes the menu and nothing happens. Flashback is turned off in the OneConfig mods menu. Clicking a mod card's name bar toggles it, so it is easy to turn off by accident.

### Solution

Open the OneConfig mods menu and turn Flashback back on.

## Search does not find a mod's options

Search only covers mods that have a page in OneConfig. Options that live in a mod's own Mod Menu screen, for example BactroMod, are not found. Support for more of these screens is being added.

## Mod switch on the card and on its page do not match

Seen with Simple Nick Hider. If you turn the mod on or off from its card, its settings page can still show the old state.

Known bug, being fixed. Open a support ticket with your latest.log.

## Hotbar, hearts and hunger at the top left with a OneConfig profile

The profile lost its HUD positions. Reset each HUD in the HUD editor: hover it and press `Ctrl+R`.

Known bug, being fixed. Open a support ticket with your latest.log.

## Old key still works after clearing or changing a keybind

After clearing or changing a OneConfig keybind, the old key still triggered it.

Fixed in OneConfig 1.13.0. Update (OneClient: restart the launcher).

## Reset a HUD's position

Open the HUD editor, right-click the HUD and choose **Reset position**.

## Keep a HUD the same size when its text changes

Open the HUD editor, click the HUD and turn on **Static size** under Size.

## HUDs too big or hotbar off screen with a fractional GUI scale

With a fractional GUI scale such as 3.5, for example from Precise GUI Scale or GUI Slider, HUDs draw too big. The hotbar and hearts can go off screen. Whole numbers are fine.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

If you moved HUDs by hand because of this, use **Reset position** on them once it is fixed.

## OneConfig key reacts to only part of its combo

In the menu and the HUD editor, G alone triggered the keybind when it was set to Ctrl + G.

Fixed in OneConfig 1.13.0. Update (OneClient: restart the launcher).

## HUD Scale shows 1x with Follow GUI Scale off

The number is relative to the GUI scale you had when you turned **Follow GUI Scale** off, so it does not show the real scale. The HUD's size is right.

Known bug. Fixed in the next OneConfig update. Restart the launcher once it is out. Scale then shows the real number, such as 3x at GUI scale 3.

## The OneConfig welcome popup shows on every launch

It can also show raw text such as `oneconfig.notification.first_launch.title`. The popup opens before the config has loaded, so OneConfig does not remember that you have seen it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Unbind a key

Since OneConfig 1.13.0, hover the keybind field and click the ×, or press Escape while setting the key. Backspace and Delete can now be bound as keys.

## Hide the OneConfig button in the pause menu

Since OneConfig 1.13.0 there is a switch for it in OneConfig's **Preferences**.

## Hide HUDs behind the OneConfig menu

Turn on **Hide HUD in Menu** in OneConfig's settings (OneConfig 1.13.0 and newer).

## Fixed in the next OneConfig update

Restart the launcher once it is out.

* **Changes made in a mod's own settings screen (YACL) do not show in OneConfig.**
* **Short searches such as `fov` also find unrelated options.**
* **Config previews stay blank at very low FPS, or are far too small with VulkanMod (1.21.11 and 26.1).**
* **Clicks on HUD elements are lost or land on the wrong button.**
* **A settings screen opened with a chat command, such as `/crashpatch`, closes right away.**

## "The UI hit a rendering error and had to close" (`Key ... was already used`)

The log says, for example, `Key "bobby" was already used`. The mods menu has the same mod card twice. Restart the game to clear it.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Closing a mod's screen goes to the title screen instead of OneConfig

It happens with screens that open from a button in a mod's settings (YACL), also while you are in a world.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The Mods page goes back to All after you open a mod

If you pick another tab, such as HUD, open a mod and go back, the page shows **All** again.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The HUD editor's shortcuts button covers a HUD

The button can sit on top of a HUD and take its clicks.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## uku's Armor HUD does not turn off from its card

Clicking the bottom of the card on the Mods page only opens the HUD editor.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The game hangs forever while starting

Two parts of OneConfig can wait for each other during startup. It is very rare. Close the game and start it again.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A preset or reset button in a mod's settings does not save

Some mods have a button that changes several options at once, for example BlindMe and Jet Lag. OneConfig shows the new values, but the mod keeps the old ones.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A keybind such as Ctrl + G is missed when you press it very quickly

If you let go of Ctrl right after pressing G, the keybind may not trigger, or one set to only G triggers instead.

Known bug. Fixed in the next OneConfig update. Restart the launcher once it is out.

## Bold shows as off for a group of HUDs, but some are bold

The button in the group's settings only shows as on when every HUD in the group has it on. Select one HUD to see its own setting.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A HUD's Shadow setting changes nothing

The HUD's shadow color is saved as fully transparent, so no shadow shows with any option. Pick a shadow color you can see.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Outlines flicker in the HUD editor with Gnetum

The outlines of Minecraft's own HUD parts blink, because Gnetum draws those parts in different frames.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The back button goes to a page from the last time the menu was open

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Some options stay hidden until you restart

For example, the PolyPlus watermark's position and scale do not show after you turn the watermark on in the first-time setup. Restart the game to see them.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A HUD moves after you switch fullscreen on or off

Seen with text HUDs such as EvergreenHUD's CPS HUD. A column of HUDs that are joined together can also move, or come apart after you restart the game.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Font weights such as Thin or Black change nothing

The Minecraft font only has one weight. Pick a font with more weights, such as Poppins. The next OneConfig update grays out weights the font does not have.

## The game minimizes after you pick a file (exclusive fullscreen, Windows)

The file window takes the focus, so Windows minimizes the game, and your clicks then land outside it. Click the game in the taskbar to go back. It happens on 1.8.9, 1.21.1 to 26.2 and 26.4.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## The preview in a mod's settings looks uneven (1.8.9 and 1.21.1)

One row and one column of pixels are thicker than the rest, which is easy to see in PolyCrosshair. Only the preview is wrong, not the crosshair in game.

Known bug, being fixed.

## A mod's card has no on/off switch

OneConfig does not find the switch if the mod's config file has a different name than the mod.

Known bug, being fixed. Open a support ticket and name the mod.

---
description: Vanilla Minecraft behaviour, keybinds and account settings that users report as client bugs.
---

# Vanilla behaviour that looks like a bug

## F3 combos (F3+G, F3+B, F3+T...) do nothing

The **Debug Modifier** keybind is unbound or rebound. This is often carried over from an old setup, or caused by clearing keys in Controlling's "Show Conflicts" list (it lists Debug Overlay and Debug Modifier, both F3, as a conflict). Signs: F3+A strafes left, or F3 opens the debug screen on press instead of release.

### Solution

Options > Controls > Key Binds > Debug: set **Debug Modifier** and **Debug Overlay** back to F3 (or Reset Keys). Do not clear vanilla debug keys from the conflicts list.

Also check:

* **F3 does nothing at all:** the debug overlay key was rebound (for example to `=`). Reset it to F3.
* **On a laptop:** F3 may send a media or brightness key. Hold Fn while pressing F3, or turn on Fn lock.
* **F3+B with PolyHitbox:** PolyHitbox takes over F3+B by design. Use PolyHitbox's own toggle.

## Coloured 3D crosshair (RGB axes) shows with F3 closed

The vanilla debug option `3d_crosshair` is set to Always. Press F3+F6 and set the 3D crosshair entry back to its default.

## F3 `Chunks[C] W` number is much higher than your render distance

That value is sized from the server's chunk radius, not your render distance. Check your render distance in Video Settings instead.

## "Confirm Command Execution" screen when clicking chat

Vanilla (1.21.6+) asks before running click commands the server did not register. There is no vanilla toggle. Confirm or cancel.

## Lag every time a menu or inventory opens

The narrator is on, often turned on by pressing Ctrl+B by accident. Press Ctrl+B again, or set Options > Accessibility > Narrator to Off.

## Cannot find the Particles option

It is in Sodium's settings, not OneConfig: Options > Video Settings > Sodium > Quality > Particles. Sodium Extra's separate "Particles" page is a different option. If no particles show at all, check that **All** is on there.

## Cannot send chat messages

Chat is restricted on the Microsoft account (Xbox privacy or child account settings). Allow multiplayer chat in the Microsoft / Xbox account privacy settings.

## HTTP `429` when joining a server

Mojang's session server rate limit. Wait a few minutes and join again.

## Slim (Alex) skin shows wide arms on 1.8.9

Mojang's skin data for the account is missing the slim flag, and 1.8.9 reads only that flag. Re-upload the skin on minecraft.net with the slim model selected.

## 3D skin layers: hood or hat looks flat

The hood is painted on the skin's base head layer, not the hat layer, so it cannot render in 3D. Move it to the hat layer in a skin editor.

## Black sky low in the world (1.8.9)

Vanilla void fog darkens the sky near the bottom of the world, for example on superflat.

## Blue sky below the horizon (1.8.9)

Vanilla draws a blue plane under you, which shows when you are low in the world. To hide it, open Options > Video Settings > Argentum Extras > Environment and turn off **Lower Sky**.

## Seeing through blocks from inside leaves (1.8.9)

Vanilla leaf face culling. Inside a leaf block, the faces next to it are not drawn.

## Held item jumps or vanishes after swapping from a spear (26.3)

The spear stab animation keeps playing on the next item if you swap back within about a second. Vanilla behaviour. Wait for the stab to finish before swapping.

## Harmless log messages

* A `NullPointerException` inside spark's own output is a spark bug. It does not affect the game.
* TierTagger API parse warnings are harmless.

## Chat text is invisible or very faint

Chat Text Opacity is set very low (for example 10%).

### Solution

Open Options > Chat Settings and raise **Chat Text Opacity**.

## Only the space key works in game

A Chinese (or other IME) input method is active. Vanilla does the same. Switch the keyboard input to English while playing.

## Your own potion, firework or eating particles are missing

**Particles** in Video Settings is set to **Minimal**, which stops these from spawning. Set it to **All**.

## Barriers do not all show while you hold one

Vanilla shows barrier markers at random spots around you, so some are always missing. A mod such as Visible Barriers shows all of them.

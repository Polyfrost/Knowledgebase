---
description: EvergreenHUD questions and known issues, including Keystrokes, FPS, Inventory and Media HUDs.
---

# EvergreenHUD

## Show 1% low FPS

The FPS HUD format string supports statistics.

### Solution

Add a second FPS HUD and set its format to `#low1` (1% low). Other tokens: `#low01` (0.1% low), `#p95`, `#p99`, `#avg`, `#med`. Each HUD can be placed on its own.

## The FPS HUD updates slowly

`#fps` is vanilla's counter and updates once a second.

### Solution

Use the FPS HUD **Update Rate** slider, or use `#avg`.

## Keystrokes "Custom" mode only shows one "G" key

This is intended. Custom mode draws one key per HUD, and the default key is G.

### Solution

Add one Keystrokes HUD per extra key and set the key and label on each. For the usual WASD layout, use Normal mode with rows.

## Keystrokes HUD still shows the old key after rebinding

The Keystrokes HUD only refreshed key names when its own config changed.

### Solution

Known bug. Proposed fix: [EvergreenHUD #327](https://github.com/Polyfrost/EvergreenHUD/pull/327). It also adds custom labels per key (for example LMB and RMB).

## Keystrokes light up and CPS counts while a GUI or chat is open

Keystrokes read raw keyboard and mouse state, so they count clicks even with a screen open. Since EvergreenHUD 3.10.6, keys no longer light up while you type in chat or click in a menu on 1.8.9. Update (OneClient: restart the launcher). To get the old behaviour back, turn on **Show Keys In Menus** in the Keystrokes settings.

## A white dot drifts away from the crosshair when turning

The box with a red center dot and a moving white dot is the **Mouse Strokes** HUD (Dot mode). The white dot shows mouse speed and moves on every turn by design. It is not the game cursor.

### Solution

Nothing is broken. Turn off or restyle Mouse Strokes if it is confusing.

## Inventory HUD "Held" key mode hides the HUD instead of showing it

The HUD visibility keybind flips visibility. While held, it shows a hidden HUD or hides a shown one.

### Solution

Turn the Inventory HUD off in the HUD list and keep the key mode on **Held**. It then shows only while the key is held.

## Make the Inventory HUD look like Lunar's

Inventory HUD settings > **Style: Vanilla** (uses your resource pack's container texture with item counts), then turn off **Show Title**.

## Inventory HUD loses its height after relaunch

### Workaround

In the Inventory HUD designer tab, turn **Static Size** on and off again.

## Show only the Y level

Add the Position HUD and turn off **Show X** and **Show Z**.

## Square corners on the Media HUD

Open the HUD editor, click the Media HUD and set **Background > Radius** to 0.

## Media Player HUD bar can't be clicked

This is intended. The media bar is display only.

## Armor HUD

EvergreenHUD includes an armor HUD, so you do not need a separate armor HUD mod.

## Keystrokes text has no shadow with the Poppins font

The shadow setting only worked with the Minecraft font. Fixed in EvergreenHUD 3.10.6. Update (OneClient: restart the launcher).

## Potion Effects shows every frame of an animated icon at once

Happens with resource packs that have animated effect icons. Fixed in EvergreenHUD 3.10.6. Update (OneClient: restart the launcher).

## XP Bottles to Mend is gone from the Armor HUD

It was removed on purpose in EvergreenHUD 3.10.7, because many competitive PvP servers count it as a cheat.

## Item Counter shows a wrong durability percentage

Happened with items that have more than about 21 million durability. Fixed in EvergreenHUD 3.10.7. Update (OneClient: restart the launcher).

## A custom font does not change Keystrokes and other HUDs

If you pick your own font, such as Nunito, in a HUD's Style tab, Keystrokes, Armor, Inventory, Clock, Direction, Media, Potion Effects and some other HUDs stay in the Minecraft font. The Minecraft and Poppins choices work. The bug is in OneConfig. It also affects VanillaHUD. A font set in Global does not change HUDs that already have their own font.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## HUDs shown with the visibility key do not update

If you hide a HUD and show it with its visibility key, Item Counter, Item Tracker, Item Lore, Potion Effects and Ping keep their old content, and the Media Player buttons do nothing. If the key hides Potion Effects, the vanilla effect icons stay hidden too.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Combo and Pop Combo stay at 0 on some servers (1.21.1 and newer)

They count on other servers.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Pop Combo misses totem pops

Pops from respawn anchors are not counted. After your own totem pops, the enemy's next pop is also missed unless you hit them again first.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

Hitting another player sets the count back to 0 on purpose.

## Show your health as a number

A Health HUD is being added to EvergreenHUD. It shows your own health, without absorption hearts.

## In Game Time shows AM in the afternoon

It also shows 12 PM at midnight, and with PolyTime it shows the time PolyTime sets instead of the world's time.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Bold, italic and underline do nothing on some HUDs

It happens with the Minecraft font on Keystrokes, Armor, Direction, Battery, Inventory, Item Counter, Item Tracker, Resource Pack, Media Player and Lyrics.

Known bug. Fixed in the next EvergreenHUD update. Restart the launcher once it is out.

## Combo does not count respawn anchor and bed hits

Your own blast also sets the count back to 0 when it hurts you.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Media Player with "Only Show in GUIs" does not show in the tab list

This happens even with **Show in Tab List** on. Lyrics has the same problem. Behind an open inventory, the card shows but is blurred with the background.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

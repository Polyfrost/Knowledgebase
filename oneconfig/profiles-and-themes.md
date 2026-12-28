---
description: OneConfig profiles, importing profiles and custom themes.
---

# Profiles and themes

## A new profile has default settings

This is intended. A new profile starts with default settings. Each profile keeps its own settings.

### Solution

Use **Duplicate** / **Clone** on an existing profile to copy its settings into a new profile.

## Import a profile from a zip

Import is in the Profiles page header menu, not in a profile card's menu.

### Solution

Open the Profiles page, open the header menu, choose **Import profile...** and pick the zip.

## Keybinds reset when switching profiles (1.8.9)

Switching profiles does not refresh the Minecraft binding of OneConfig keybinds.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A custom theme in custom-themes.json disappears or edits are lost

Only 8-digit `#AARRGGBB` colors and `"v":1` are accepted. Bad entries are skipped silently and removed on the next save. The file is only read once per launch.

### Workaround

* Use `#FFRRGGBB` colors.
* Include `"v":1` in each entry.
* Restart the game after editing the file.

A fix that also accepts `#RRGGBB` is coming in a OneConfig update.

## An option takes its value from the previous profile

If a profile has no saved value for an option, for example because a mod added it later, the option kept the value of the profile you used before. It gets its default instead after the update.

Known bug. Fixed in the next OneConfig update. Restart the launcher once it is out.

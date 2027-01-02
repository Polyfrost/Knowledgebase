---
description: >-
  How we answer support tickets: fix the cause instead of handing out
  workarounds, what to tell users, and when a ticket can be closed.
---

# Support Policy

OneClient ships its mods through launcher auto-update. When something we ship is broken, slow or has a bad default, the answer is a fix in code, not a workaround for the user. Every page in this knowledgebase follows these rules.

## Never tell a user to

* Disable or remove a mod that OneClient ships, or any Polyfrost mod.
* Turn off or lower one of our features or settings to avoid a bug or get FPS back.
* Switch from Vulkan to OpenGL, or stay on an older version.
* Add JVM, GC or launcher flags to hide a stutter or crash.
* Lower their settings, or accept that their GPU is too weak.

If one of these makes the problem go away, that is useful information for the developers. Write it in the ticket, keep the ticket open, and let the user know it is being fixed.

## What to tell the user instead

* **Fix already released:** "Fixed in &lt;mod&gt; &lt;version&gt;. Restart the launcher to update."
* **Fix made but not released:** "Known bug, the fix comes in the next update. Restart the launcher once it is out."
* **Not fixed yet:** "Known bug, we're fixing it." Ask for `latest.log`, and a [spark profile](../diagnosing_issues/spark.md) for FPS issues.

## A setting change "fixed" it

Ask what they changed. If changing a default fixed it, the default is the bug. Report it so the default or the feature gets fixed for everyone.

Turning a feature off for some hardware, or changing a default to avoid a broken code path, is a workaround too. So is a new opt-in setting that fixes the bug only for players who turn it on: the fix must be the default.

## Low FPS, stutter and freezes

* For low FPS, stutter, freezes (the game or the whole PC), input lag and recording problems, ask in the first reply if it also happens on another client (Lunar, or vanilla). Skip the question when the log, an article, a matching issue or an incident already gives the cause. If only OneClient does it, treat it as our bug, not their PC, unless a mod they added causes it. Do not blame the disk, drivers, OBS or the PC before you know.
* "I switched to Lunar and it's fine" is not a fix. Keep the ticket open and find what we do differently.
* Lower FPS than another client (Lunar, Badlion, Feather and others) is our bug. Ask for the FPS in both clients in the same spot, and a spark profile from each where the client can run spark. Badlion cannot run spark, so ask for an FPS screenshot instead.
* Check the spark profile was taken in a world, not the main menu or the PolyPlus lobby. If it was, ask for a new one in a world.
* Do not answer with "lower your settings" or "your GPU is weak".

## Third-party mods

* Name the mod that causes the problem in the ticket. We add compatibility on our side, or fix the other mod upstream.
* A user turning a mod off is a workaround, not a fix. Write the fix in that mod (a patch or a pull request to its developer) and keep the ticket open until a release has it.
* Mods bundled in OneClient (for example Hotwire, Sodium, Iris) are ours. Their bugs are our bugs.
* "The developer needs to fix it" is never an answer on its own.
* Popular third-party mods we do not bundle are ours to fix too, when they have over 100k downloads, are actively updated, and build every version they share with OneClient from one codebase. We fix them upstream.
* Only tell the user to remove a third-party mod when it truly cannot work: it crashes, stops the game launching, or conflicts with no way around it. These go on the launcher's bad mods list.
* If a Polyfrost mod already does the same job, tell them to swap (for example Time & Weather Changer to PolyTime and PolyWeather).
* VulkanMod and Nvidium: remove them and use Polydium's Vulkan renderer (Minecraft 1.8.9, and 1.21.11 and newer).
* Deleting old jars the user added by hand, such as test builds, is fine. If they deleted or turned off the bundled jar for it, the bundled mod stays off: tell them to turn it back on in the Mods tab.
* When sending a test build, tell the user to add it next to the bundled jar, not to replace it. Deleting the bundled jar switches the bundled mod off until they turn it back on.
* Unsupported Forge 1.8.9 mods: ask for the jar so support can be added.
* Cheat clients get no compatibility work.

## Feature requests

Check whether something already does it: a OneClient setting or style, a mod we ship, or the main mod for that job. If so, point the user to it.

## Translations

Translations go through OneConfig's Crowdin. Send wording suggestions and missing languages there.

## Closing tickets

Close a ticket only when one of these is true:

* The user confirmed a fix works.
* A question that is not a bug is fully answered.
* The cause is shown not to be ours. A bug in a mod OneClient bundles, or in a mod the user cannot play without, does not count as "not ours": keep the ticket open until the fix ships.
* The user cannot reproduce it and the logs are gone. Tell them to open a new ticket if it happens again.

Do not close a ticket because the user found a workaround, or because they typed "close" while a bug or an FPS gap is still unexplained. Bot inactivity pings are not a reason to close either.

Anticheat or screenshare tools that flag our mods are not closed either. Get the server or tool owner's contact so the flag can be fixed at the source.

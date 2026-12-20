# Screen not appearing / White background

## TL;DR

* Known bug with Fast Render and Anti Aliasing. Open a ticket
* Do not use "PojavLauncher"

## 'Fast Render' or 'Anti Aliasing'

Although this should be fixed, issues may still occur while using these features. This is because NanoVG (the tool we use for rendering our GUIs) use "framebuffers", which these features disable. Open a ticket in [our Discord](https://inv.wtf/polyfrost) with your `latest.log` so we can track it.

Temporary, until the fix ships, turn these off:

<figure><img src="../.gitbook/assets/Fast Render Screenshot.png" alt=""><figcaption><p>Located in "Options -> Video Settings -> Performance." To disable, click the "Fast Render" button.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Anti-Aliasing Screenshot.png" alt=""><figcaption><p>Located in "Options -> Video Settings -> Quality." To disable, drag "Antialiasing" to the left and <strong>restart your game</strong>.</p></figcaption></figure>

## Do not use PojavLauncher

PojavLauncher is a launcher for Android and iOS phones. This will not work with OneConfig, although a fix is in the works with the developers.

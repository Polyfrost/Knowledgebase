---
description: PolyHitbox settings and known issues.
---

# PolyHitbox

## No hitboxes show

PolyHitbox is off by default.

### Solution

OneConfig > PolyHitbox > turn on **Enabled**. Boxes then show without F3+B.

If F3+B says "Hitboxes: shown" but nothing draws, check **Options > Chat Settings > Reduced Debug Info**. When it is on, vanilla hides hitboxes, and PolyHitbox does the same on purpose. Turn it off. A server or world can also force it with the `reduced_debug_info` game rule. A notice in the PolyHitbox settings is being added. If vanilla F3+B works but PolyHitbox still draws nothing on 1.21.11 with Vulkan, it is a known bug. Report it.

## F3+B does not turn off hitboxes

PolyHitbox takes over F3+B. With the show condition on **Always**, F3+B only flips the toggle and the boxes stay.

### Solution

* Set the show condition to **Toggled** so F3+B hides and shows boxes.
* On laptops, fn+F3+B may not reach the game as F3 held. Turn on fn lock.

## "Different Color on Hover" does nothing

The hover color defaults to the same color as the normal outline (white).

### Solution

Pick a different hover color (the second color swatch). It only shows on the entity under your crosshair within reach.

## Lines are thinner than in Combat Hitboxes

PolyHitbox thickness is a multiple of vanilla line width (2.5 px), not pixels. Combat Hitboxes 4 equals PolyHitbox 1.6. **Thin Lines with Distance** (on by default) also makes far lines thinner.

### Solution

Divide the pixel value by 2.5. Turn off **Thin Lines with Distance** for a constant width.

## View ray still shows after turning it off

The line is usually the eye height line, not the view ray. If PolyHitbox **Enabled** is off, F3+B shows vanilla hitboxes with their own blue view arrow. A category with **Override General** on keeps its own view ray setting.

### Solution

Turn off **Eye Height** too, make sure PolyHitbox is **Enabled**, and check per-category overrides.

## Hitboxes render wrong through glass (1.8.9)

Fixed in PolyHitbox 1.4.7. Update (OneClient: restart the launcher).

## Boat edges hidden at plank walls

Lines flush against a block face or corner were hidden. Fixed in PolyHitbox 1.4.7. Update (OneClient: restart the launcher).

## Lines cannot go as thin as vanilla (1.8.9)

The thinnest line PolyHitbox allowed was thicker than the thinnest vanilla one. Since PolyHitbox 1.5.1 the thickness sliders go down to 1 pixel. Update (OneClient: restart the launcher).

## Draw Over Entity turns off next to nearby blocks

Fixed in PolyHitbox 1.5.1. Update (OneClient: restart the launcher).

## Hitboxes stay hidden because of a bad config value

Known bug. Fixed in the next PolyHitbox update. Restart the launcher once it is out.

## Low FPS with many hitboxes on screen

Drawing many hitboxes at once, such as in a full lobby, costs a lot of CPU time, mostly with **Draw Over Entity** on.

Known bug, being fixed. Open a support ticket with your latest.log and a spark profile so we can track it.

## Hide only the fishing bobber's hitbox

There is no separate setting for it yet. On 1.8.9 the bobber follows **General**, so turning off **Projectile** does not hide it. A **Fishing Bobber** category is being added.

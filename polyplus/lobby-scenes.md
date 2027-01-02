---
description: Messages from the PolyPlus lobby scene check and scene capture, and what to do about them.
---

# Lobby scenes

PolyPlus can capture a spot in your world and use it as a lobby scene. These messages come from that feature.

## "Needs <pack> above <pack>"

Error: `Needs <pack> ...` (the rest of the text can be cut off on the scene card)

Your resource packs are in a different order than when the scene was captured. The full message is "Needs <pack> above <pack>".

### Solution

Reorder your resource packs to match the order used when the scene was captured.

## "Too dark here. Add some lights."

Error: `Too dark here. Add some lights.`

The scene check needs an average light level of about 6. Caves with few lights fail.

### Workaround

Place more light sources until the Lights score passes. A PolyPlus update lowers the limit for caves.

## "Scene capture is off while a server resource pack is in use"

Error: `Scene capture is off while a server resource pack is in use`

This is intended. Scenes are drawn later with your own packs, so textures from the server pack would not show. Automatic capture stays off on servers with a resource pack.

### Solution

Capture the scene in a session without a server pack. A PolyPlus update allows manual capture with a warning instead.

---
description: Chatting tabs and chat background settings.
---

# Chatting

## The PARTY tab hides server and other messages

This is intended. Tabs are view filters. PARTY only shows party chat (in Bedwars that is usually your team) and prefixes your messages with `/pc`.

### Solution

Click the **ALL** tab to see everything. Shift+click selects several tabs. Hidden messages are not lost.

## Where is the chat background / transparent chat setting?

The HUD editor's **Chat Window** settings only show Visibility Keybind. The background is a Chatting setting.

### Solution

Open the **Chat Visuals** (Chatting) settings > General > **Chat Background Color**.

## Chat tab is empty or loses old messages (1.8.9)

A tab such as PARTY or GUILD showed no old messages, or they disappeared after a few minutes. On 1.8.9, every message the open tab hid cut the whole chat history back to 100 messages.

Fixed in Chatting 3.2.11. Update (OneClient: restart the launcher).

## PARTY or PM tab misses some messages

Messages that another mod recolors or shortens did not show in these tabs. Fixed in Chatting 3.2.10. Update (OneClient: restart the launcher).

## Chat still shows after hiding it with the Chat Window keybind

Fixed in Chatting 3.2.10. Update (OneClient: restart the launcher).

## Turn off the hover background and the copy and delete buttons

Turn off **Hover Highlight** in the Chatting settings. Needs Chatting 3.2.10 or newer.

## Chat only shows while it is open

Since Chatting 3.2.10, hiding **Chat Window** in the HUD editor also hides chat until you press T. Before that, hiding it did nothing, so chat can disappear after the update if it was hidden earlier.

### Solution

Open the HUD editor and show **Chat Window** again. If it is not hidden, open a support ticket with your latest.log.

## Chat jumps when you delete a message

Clicking the delete button on a chat line moved the chat away from where you had scrolled. In a chat tab, it could also do nothing or hide other messages.

Fixed in Chatting 3.2.11. Update (OneClient: restart the launcher).

## Player heads in chat disappear when the player leaves

Fixed in Chatting 3.2.11. Update (OneClient: restart the launcher).

## Delete only one line of a message with Ctrl

Chatting 3.2.11 removed this. The delete button now always deletes the whole message.

## Chat tabs or chat shortcuts are gone

If the game could not read `chattabs.json` or `chatshortcuts.json`, Chatting replaced the file with a new one. After the update it keeps the old file as a `.broken` copy and tells you.

Known bug. Fixed in the next Chatting update. Restart the launcher once it is out.

## Crash when a chat screenshot fails (1.21.1 and newer)

Known bug. Fixed in the next Chatting update. Restart the launcher once it is out.

## Chat Window settings reset on every start

It happens when the vanilla **Chat Text Size** is at 0% (OFF). Chatting then saves a position that OneConfig cannot read.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Short freeze when you switch chat tabs, search or take a chat screenshot

It is worse with many chat messages and many players online.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Enter on an empty chat box sends `/pc` (1.21.1 and newer)

With a tab such as PARTY selected, Chatting sends the tab's command without a message. Hypixel answers with `Usage: /party chat <message>`, which only shows in the ALL tab.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## A leave message is indented but has no player head

It happens when the line above is a message from the same player. Chatting takes the leave message for another message from them and hides the repeated head.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Short freeze when you switch chat tabs, search or take a chat screenshot

Known bug. Fixed in the next Chatting update. Restart the launcher once it is out.

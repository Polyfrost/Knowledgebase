---
description: OneClient issues on Windows on ARM (Snapdragon X) PCs.
---

# Windows on ARM

These apply to Windows 11 on ARM, such as Snapdragon X laptops.

## "Java required - No Java 25 runtime was found" every launch

The launcher rejected the ARM64 Java because one optional file has no ARM64 build.

### Solution

Fixed in OneClient 2.14.0. Update (OneClient: restart the launcher), or use the native ARM64 launcher build. Then pick the Java folder once more.

## Java download never finishes

The ARM64 Java was filtered out by an architecture check. Fixed in OneClient 2.14.0. Update (OneClient: restart the launcher).

## Game runs as x64 instead of ARM64

The launcher used x64 Java even when ARM64 Java was picked. Fixed in OneClient 2.14.0, which uses native ARM64 Java for 1.21.2 and newer. Update (OneClient: restart the launcher).

## Launcher menus lag

See [Launcher window is black or blank](launcher-black-window.md#launcher-menus-lag-on-windows-on-arm).

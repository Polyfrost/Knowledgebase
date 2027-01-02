---
description: Fixes for Java download, setup and Java runtime crashes in the OneClient launcher.
---

# Java problems

## Java download fails with almost no disk space

Free up space on the drive, then retry the download.

## "Selected path is not a valid java installation"

In the "Java required" prompt, "Choose folder" was used and a Minecraft folder was picked instead of a Java folder. Pick **Download** in the prompt and let OneClient install Java.

If you do add your own Java, pick the JDK's top folder (the one that contains `bin`).

## The launcher does not find my own Java

It can miss Java installed with Scoop on Windows, or with Homebrew or SDKMAN on macOS, which is being fixed. It also ignores `JAVA_HOME` on macOS and Linux, which is fixed in the next OneClient launcher update. You do not need your own Java: OneClient can install it for you.

## Game crashes at start because the managed Java is broken

Errors such as:

* `UnsatisfiedLinkError: no awt in system library path` / `no extnet in system library path`, then `Could not initialize class sun.nio.ch.Net`
* A Windows error that `jli.dll` was not found
* `FileNotFoundException ...\metadata\java\microsoft-jdk-25...\lib\...`, game exits with code 1

The Java that OneClient installed is missing files. This happens after a PC cleaner deletes files, or after a reinstall while a game was still using that Java. Verify Files does not check Java. Automatic repair is in progress for a later launcher release.

### Workaround

1. Close the launcher.
2. Delete the `microsoft-jdk-25...` folder in `%appdata%\Polyfrost\OneClient\metadata\java\`.
3. Open the launcher and launch. It downloads Java again.

## JVM crash with `EXCEPTION_ACCESS_VIOLATION` on Java 25

Seen on 1.21.11, in compiled code or in `jvm.dll`. The launcher turns on compact object headers, and Java 25 has a bug with them that can corrupt the game's memory.

This is a bug in Java 25 itself. Open a support ticket with your latest.log and the `hs_err_pid` file, so we can check that it is this bug.

## `Invalid maximum heap size: -Xmx4096M` (Windows)

The game closes before it starts. The launcher picked a 32-bit Java 8, which cannot use that much RAM. This happens when it is the only Java 8 on the PC.

Known bug, being fixed.

### Workaround

1. Uninstall the 32-bit Java 8 in Windows Settings.
2. Restart the launcher and launch again.
3. Pick **Download** in the "Java required" prompt.

## Whole PC loses internet or the mouse freezes while the game runs

Seen on 1.21.11 on a 2-core CPU with 8 GB RAM, only on Java 25.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## `Setting up Java 25 from Microsoft failed: Access is denied. (os error 5)`

Something on the PC blocks a file while the launcher installs Java. Restart the launcher and try again.

If it still fails, open a support ticket with your launcher log.

## `Unrecognized VM option 'UseBASE64Intrinsics'` (1.8.9)

The instance is set to an older Java, such as Java 8, which does not know this option. OneClient's 1.8.9 bundles need Java 25, so set the instance's Java back to Automatic.

Older versions that need Java 8, such as 1.16.1, fail the same way with Fabric Loader 0.20.1. Known bug. Fixed in the next OneClient launcher update.

It can also happen right after you accept the Java download, because the game starts before the new Java is ready. Wait for the download to finish, then launch again. Known bug, being fixed.

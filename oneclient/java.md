---
description: Fixes for Java download, setup and Java runtime crashes in the OneClient launcher.
---

# Java problems

## Java download fails with a hash mismatch

Errors: `hash mismatch` (sometimes says SHA-1 or sha256) on the Microsoft JDK 21 or 25 download, `java setup was cancelled`, or the launcher downloading Java over and over.

Microsoft re-published its JDK files under the same name, so the launcher's checksum did not match.

### Solution

Fixed in OneClient 2.13.1. Update (OneClient: restart the launcher), then retry. On an older launcher, picking another Java provider (Mojang runtime or Oracle) also works.

## Java download fails with almost no disk space

Free up space on the drive, then retry the download.

## "Selected path is not a valid java installation"

In the "Java required" prompt, "Choose folder" was used and a Minecraft folder was picked instead of a Java folder. Pick **Download** in the prompt and let OneClient install Java.

If you do add your own Java, pick the JDK's top folder (the one that contains `bin`).

## Game crashes at start because the managed Java is broken

Errors such as:

* `UnsatisfiedLinkError: no awt in system library path` / `no extnet in system library path`, then `Could not initialize class sun.nio.ch.Net`
* `FileNotFoundException ...\metadata\java\microsoft-jdk-25...\lib\...`, game exits with code 1

The Java that OneClient installed is missing files. This happens after a PC cleaner deletes files, or after a reinstall while a game was still using that Java. Verify Files does not check Java. Automatic repair is in progress for a later launcher release.

### Workaround

1. Close the launcher.
2. Delete the `microsoft-jdk-25...` folder in `%appdata%\Polyfrost\OneClient\metadata\java\`.
3. Open the launcher and launch. It downloads Java again.

## Pinned Java (for example GraalVM) gets replaced by Microsoft Java

Fixed in OneClient 2.14.1. Update (OneClient: restart the launcher). A pinned Java is now only replaced by one from the same vendor.

## JVM crash with `EXCEPTION_ACCESS_VIOLATION` on Java 25

Seen on 1.21.11 on an older Intel CPU, in compiled code. Compact object headers on Java 25 trigger it.

### Workaround

Add `-XX:-UseCompactObjectHeaders` to the instance JVM arguments.

## Whole PC loses internet or the mouse freezes while the game runs

Seen on 1.21.11 on a 2-core CPU with 8 GB RAM, only on Java 25. The cause is not known.

### Workaround

Set the instance's Java to 21. FPS is a bit lower, but the freezes stop.

## Windows on ARM

See [Windows on ARM](windows-on-arm.md) for "No Java 25 runtime was found" and ARM64 Java problems.

---
description: Downloading, installing, updating and uninstalling the OneClient launcher, plus where its files and logs are.
---

# Installing and updating the launcher

## Which download to pick

* **Intel Mac:** if macOS says "This app is not supported on this Mac", you got the Apple Silicon build. Open the download dropdown and pick **macOS x86 (Intel)**, or get the x64 `.dmg` from the GitHub release.
* **Windows:** pick the x64 (x86\_64) installer. x64 and x86\_64 are the same thing. Only Snapdragon / ARM PCs need the ARM64 build.
* **Download fails in Opera:** use a different browser.
* **Android / mobile:** not supported. Errors like `No supported graphics backend` come from the mobile launcher, not OneClient. There is no promise of mobile support.

OneClient is a launcher, not a mod loader. It installs and runs Fabric (or Ornithe on 1.8.9) for you.

## Linux packages

* **Arch:** install `oneclient-bin` from the AUR. The `oneclient` package builds from source, which takes around 10 minutes per update. Its last step (linking) takes a long time and a lot of RAM. It is not hung, so wait and keep RAM free.
* **AppImage:** updates itself. Restart the launcher.
* **Ubuntu .deb:** see [Linux](linux.md) if the game window does not show.

## Updating the launcher

The launcher updates itself. Restart it to apply an update.

## Launcher shows "Downloading OneClient x.y.z" on every start

The launcher downloads the update, closes, and the next start is still the old version.

* **Installed in a custom folder:** the updater installs to the default folder, so the copy you start never changes. Check your shortcut target (right-click > Properties). A fix that installs into the running folder is coming in a launcher update.
* **Installer never runs:** download the latest installer from the OneClient website and install it by hand. Newer launcher versions show a manual-download notice instead of looping.

## "Update failed" on macOS: `Read-only file system (os error 30)`

The launcher runs from a place macOS does not let it write to, such as the opened `.dmg`, so it cannot replace itself. The same error is in the launcher log.

1. Close the launcher.
2. Download the latest `.dmg` and open it.
3. Drag OneClient into your **Applications** folder.
4. Eject the `.dmg` and open OneClient from Applications.

It can update itself from there.

## Downloads are very slow or stuck

Some network routes to the download servers are slow. Try Cloudflare 1.1.1.1 / WARP, then download again.

If small files work but libraries and art fail on every try, the network may freeze each connection after about 16 KB. Known bug, being fixed: the launcher will continue such downloads in small pieces. Open a support ticket with the launcher log.

For other download errors, see [Sign-in and network problems](sign-in-and-network.md).

## Library download count stops short (for example 43/47)

A display bug. Some libraries only hold native files and are counted but never shown as done. Nothing is missing. Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out.

## Data folder in OneDrive

Error: `SQLite code 14`, or configs that cannot be saved.

OneDrive sync locks files in the OneClient data folder. Move the data folder out of OneDrive: launcher Settings > **Reset to default location**.

## Moving OneClient to a new drive

* Copy the `%APPDATA%\Polyfrost` folder to the new location.
* To move the launcher folder: Launcher settings > Folders and files > **Launcher Folder**.

## Redo onboarding

Reinstalling keeps the data folder, so onboarding does not show again. Close the launcher, open `%appdata%\Polyfrost\OneClient\settings.json`, set `seen_onboarding` to `false`, and open the launcher again.

## Uninstall fully (Windows)

1. Uninstall OneClient in Windows Settings > Apps.
2. Delete `%appdata%\Polyfrost` and `%localappdata%\Polyfrost`.

## Where are the logs?

The launcher log and the game log are different files. Send the right one, and zip large logs before uploading.

**Launcher logs** (one file per launcher start). Press Ctrl+Shift+O in the launcher (2.10.0+) to open the folder, or go to:

* Windows: `%APPDATA%\Polyfrost\OneClient\logs`
* macOS: `~/Library/Application Support/Polyfrost/OneClient/logs`
* Linux: `~/.local/share/Polyfrost/OneClient/logs`

If the newest log there is old, check the legacy folder:

* Windows: `%LOCALAPPDATA%\Polyfrost\OneClient\data\logs`
* macOS: `~/Library/Application Support/org.Polyfrost.OneClient/logs`
* Linux: `~/.local/share/oneclient/logs`

**Game log** (`latest.log`): `%appdata%\Polyfrost\OneClient\.minecraft\logs` on Windows. This is the shared game folder. Instances with their own folder have a `logs` folder in the instance directory.

## OneForAll is not OneClient

OneForAll is a fork made by other people, not by Polyfrost. We can't help with it. Download OneClient from [polyfrost.org/projects/oneclient](https://polyfrost.org/projects/oneclient).

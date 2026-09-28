# Installing

How to get Open Wallpaper Engine onto your Mac, what happens the first time you open it, and what to do next.

## Download

> [!NOTE]
> **The notarized download is coming soon.** When it is published, it will be on the [Releases page](https://github.com/deepratna-awale/open-wallpaper-engine-mac/releases) and on the project website, as a DMG and a zip with SHA-256 checksums. Until then you can [build the app from source](Building-and-Running).

Once a release is available:

1. Download the DMG.
2. Open it and drag **Open Wallpaper Engine** to **Applications**.
3. Open the app from Applications.

## Gatekeeper

Release builds are signed with a Developer ID, built with the hardened runtime, **notarized by Apple** and stapled. macOS therefore opens them without a Gatekeeper warning. The first time, macOS asks you to confirm opening an app downloaded from the internet; choose **Open**.

If you built the app yourself and signed it to run locally, macOS may treat it differently; see [Building and running](Building-and-Running).

You can check a download yourself; the commands are in [Releasing](Releasing) under "Verifying a download".

## First launch

On first launch the main window opens centred, with a **welcome sheet** on top. It has four pages; use **Next**, **Back** and **Finish** (Return presses Next or Finish).

| Page | What it introduces |
|---|---|
| **Welcome to Open Wallpaper Engine** | Every wallpaper type, the Steam Workshop built in, one wallpaper per display |
| **Scenes, Effects and Music** | The full effect stack, Sync to Music, the Scene Inspector |
| **Make It Yours** | Video and image URLs, playlists and favourites, tuning every property |
| **Runs Quietly in the Background** | Battery-friendly rules, performance settings, the menu bar icon |

The checkbox **Never show this again until next update** keeps the sheet from coming back. You can show it again from **Help › Debug › Reset First Launch**.

The app also adds an icon to the menu bar. See [Menu bar and keyboard shortcuts](Menu-Bar-and-Keyboard-Shortcuts).

## What to do next

1. **For scene wallpapers**, install the Wallpaper Engine assets: [Wallpaper Engine assets](Wallpaper-Engine-Assets). The menu bar menu shows **Set Up Assets…** while they are missing.
2. **For the Workshop**, log in to Steam: [SteamCMD and Steam login](SteamCMD-and-Steam-Login).
3. **For audio-reactive wallpapers**, grant the Screen & System Audio Recording permission: [Permissions](Settings-Plugins-Permissions-Diagnostics-About).
4. Add wallpapers: download from the [Steam Workshop](Steam-Workshop) or [import your own](Importing-Wallpapers).

## Updating and uninstalling

- **Update:** replace the app in Applications with the new version.
- **Uninstall:** quit the app and move it to the Trash. Your wallpapers stay in the [Wallpaper storage](Wallpaper-Storage) folder (by default `~/Documents/Open Wallpaper Engine`), which also holds the assets copy (`.owe-assets`). Settings live in the app's defaults, and SteamCMD (if OWE installed it) in `~/Library/Application Support/Open Wallpaper Engine/steamcmd`. Delete those yourself if you want them gone.

Read more (for developers): [Releasing](Releasing)

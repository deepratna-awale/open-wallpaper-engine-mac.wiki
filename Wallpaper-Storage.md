# Wallpaper storage

All your wallpapers, Workshop downloads, their dependencies and the Wallpaper Engine assets copy live in one folder: the **Wallpaper Storage** folder. This page explains where it is and how to move it.

## Where it is

| | Location |
|---|---|
| **Default** | `~/Documents/Open Wallpaper Engine` |
| **Custom** | Any folder you choose in **Settings › Assets › Wallpaper Storage** |

Inside it:

| Item | What it is |
|---|---|
| `<Workshop ID>` folders | Workshop wallpapers and their dependencies |
| Other folders | Imported wallpapers, wallpapers made with **New Wallpaper…** or **Save as New Wallpaper…**, and WE's default wallpapers |
| `.owe-assets` (hidden) | The [Wallpaper Engine assets](Wallpaper-Engine-Assets) copy |
| `.owe-cache` (hidden) | Optimised textures (see **Optimise textures** in [Settings › Optimizations](Settings-General#rendering)) |
| `.owe-download` (hidden) | Download staging area; finished items are moved into place from here. A leftover `.owe-steamcmd` from an earlier beta can be deleted. |
| Hidden index files | Which items were downloaded only as dependencies |

> [!IMPORTANT]
> **Every** download lands in this folder, including Workshop dependencies and previews you apply. If the folder is on a drive that isn't connected, downloads **fail** with that reason; nothing silently falls back to another folder. Settings shows "… isn't connected. Workshop downloads fail until you connect it or choose another folder."

## Moving it

1. Open **Settings › Assets › Wallpaper Storage** and click **Choose...**.
2. Pick a folder. OWE asks:
   - **Move Current Wallpapers** – moves your wallpapers to the new folder. Hidden folders, such as the `.owe-assets` copy, are not moved: afterwards, check **Settings › Assets** and install the assets again if it says **Missing**.
   - **Use Empty Folder** – leaves them where they are and uses the new folder from now on.
   - **Cancel**.
3. **Use Default Location** returns to `~/Documents/Open Wallpaper Engine`.

Saved display assignments, recent wallpapers and the downloaded-items index follow a moved library.

**Settings › Assets › Library Folders** can add more folders of wallpapers; their wallpapers are listed in the Installed tab too, but downloads always go to the storage folder.

## Other data OWE keeps

| Data | Where |
|---|---|
| Settings, playlists, per-display assignments, properties | The app's preferences (bundle ID `app.openwallpaperengine`) |
| The Steam login (account name, SteamID, sign-in token) | The macOS Keychain |
| Translated shader cache | `~/Library/Caches/app.openwallpaperengine/shader-variants` |
| The app's recent log (Report a Problem) | `~/Library/Caches/app.openwallpaperengine/Logs` (`current.log`, `previous.log`) |
| Other caches (loading pictures, editor previews, scene video textures, repaired videos) | `~/Library/Caches/Open Wallpaper Engine` |

## Caches and disk space

The caches clean up after themselves: entries unused for 60 days are deleted a while after launch and then daily in the background. What the wallpapers on screen use is always kept, and a deleted wallpaper's repaired videos go with it.

**Settings › Performance › Caches** shows the **Cache Size** (macOS's GPU shader cache for the app included) and has **Clear Caches…**, which deletes the caches now except what is in use. Wallpapers load slower once afterwards while their caches are made again, and the GPU shader cache is cleared the next time the app starts. See [Settings › Performance](Settings-Performance#caches).

To free more space, **Settings › Optimizations › Converted Wallpapers** can remove the original packages of converted wallpapers (see [Importing wallpapers](Importing-Wallpapers#converted-wallpapers)).

See [Privacy](Privacy) for what leaves your Mac (nothing but Steam traffic).

Read more (for developers): [Assets system](Assets-System) and [UI, localization and settings storage](UI-Localization-and-Settings-Storage)

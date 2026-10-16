# Requirements

What you need to run Open Wallpaper Engine, and what each optional part is for.

## Required

| Requirement | Details |
|---|---|
| **macOS 14 Sonoma or later** | On a Mac with Metal. The app's deployment target is macOS 14. |

## Optional, per feature

| Feature | What you need |
|---|---|
| **Scene wallpapers** | Wallpaper Engine's assets, installed from a Steam account that **owns Wallpaper Engine**, or an existing Wallpaper Engine folder. See [Wallpaper Engine assets](Wallpaper-Engine-Assets). |
| **Steam Workshop downloads** | A Steam account that owns Wallpaper Engine, and SteamCMD. OWE downloads SteamCMD from Valve for you; Homebrew's `steamcmd` also works. See [SteamCMD and Steam login](SteamCMD-and-Steam-Login). |
| **Browsing and searching the Workshop** | A free Steam Web API key. See [Steam Workshop](Steam-Workshop). |
| **Audio-reactive wallpapers** | The **System Audio Recording** permission (on macOS 14.2 and later; **Screen Recording** before). See [Permissions](Settings-Plugins-Permissions-Diagnostics-About). |
| **Audio from a microphone or loopback device** | The **Microphone** permission, asked when you choose an **Audio recording device** in [Settings › Optimizations › Audio](Settings-General#audio). |
| **Now Playing** (track title, artist, album art in wallpapers) | macOS 15.4 or later for the live session (earlier versions use an older system path), and **Media integration support** turned on in [Settings › Optimizations](Settings-General#optimizations). |
| **Liquid Glass interface** | macOS 26. Earlier versions keep the familiar look. |
| **"Ultra (Display HDR)" output** | A display with extended dynamic range (EDR) headroom. |
| **HDR videos in HDR** | An EDR display; with the Metal video framework, also **Post-Processing › Ultra (Display HDR)**. See [Video wallpapers](Video-Wallpapers#hdr-videos). |
| **Web wallpapers that need Chromium**, and web or WebM wallpapers that move in the screen saver | The optional **Chromium web engine** plugin (Settings › Plugins). |
| **The live screen saver** while the app isn't running | Open Wallpaper Engine's background item allowed in System Settings › General › Login Items. See [Screen saver](Screen-Saver). |
| **Depth maps** in the editors | The optional **Depth Map Generation** plugin. |
| **The Wallpaper Editor** | The [Wallpaper Engine assets](Wallpaper-Engine-Assets) for scenes, effects, templates and snippets. See [Wallpaper Editor](Wallpaper-Editor). |
| **Live Photo lock screens** | An iPhone or iPad with iOS / iPadOS 17 or later. |

> [!NOTE]
> You don't need to install shader tools. WE's GLSL shaders are translated to Metal by a compiler built into the app.

## What works without Steam

Video and web wallpapers you already have can be imported and played without Steam or Wallpaper Engine. See [Importing wallpapers](Importing-Wallpapers).

Read more (for developers): [Building and running](Building-and-Running)

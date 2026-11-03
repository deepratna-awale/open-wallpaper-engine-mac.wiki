# What is Open Wallpaper Engine?

Open Wallpaper Engine (OWE) is a Mac app that shows animated, interactive wallpapers on your desktop. It reads wallpapers in **Wallpaper Engine's own format**, so items from the Steam Workshop and wallpapers you make yourself both work.

## What it plays

Wallpaper Engine wallpapers are folders with a `project.json` and their content: a `scene.json` or `scene.pkg` with textures, materials and shaders for scenes, a video file, or an HTML page. OWE reads those files directly.

| Type | What it is | In OWE |
|---|---|---|
| **Scene** | Layered 2D/3D artwork with effects, particles, text, scripts, lights and sound | Rendered natively with Metal through each wallpaper's original shaders, translated to Metal. See [Scene wallpapers](Scene-Wallpapers). |
| **Video** | A looping video file | MP4, MOV and M4V through AVFoundation, HDR videos in HDR with **Ultra (Display HDR)**; WebM through WebKit (or Chromium when that plugin is installed). See [Video wallpapers](Video-Wallpapers). |
| **Web** | An HTML/JavaScript/WebGL page | Played in WebKit, or in the optional Chromium web engine plugin, with WE's web API. See [Web wallpapers](Web-Wallpapers). |
| **Application** | A Windows program | **Not supported** and never will be: these are Windows executables. |

> [!IMPORTANT]
> Scene wallpapers need Wallpaper Engine's built-in effects, shaders, materials and fonts, and so does most of the Wallpaper Editor. OWE doesn't ship them; it installs them from **your own** Wallpaper Engine copy on Steam. Video and web wallpapers play without them. See [Wallpaper Engine assets](Wallpaper-Engine-Assets).

## Highlights

- **Faithful rendering.** WE's own shaders, effects, particle systems, timelines and SceneScript, implemented from WE's formats rather than look-alikes.
- **Every display.** A different wallpaper on each display, or one on all of them. A wallpaper shown on several displays is rendered once.
- **Steam Workshop inside the app**, with WE's filters, automatic dependency downloads, and one Steam sign-in with the Steam mobile app; nothing else to install.
- **Audio-reactive** wallpapers driven by the sound your Mac plays, and **Now Playing** information on macOS 15.4 or later.
- **Performance controls**: quality presets, FPS, resolution, particle budget, a lower preset on battery, and playback rules for battery, fullscreen and other apps. See [Battery and power](Battery-and-Power).
- **A live screen saver** that draws your wallpaper while it runs. See [Screen saver](Screen-Saver).
- **A Wallpaper Editor** in the spirit of Wallpaper Engine's: layers, effects, particles, timelines, SceneScript, user properties, FBX and OBJ models and effect shaders. **New Wallpaper…** starts one from a picture or a template. See [Wallpaper Editor](Wallpaper-Editor).
- **Play in Window**, hotkeys for wallpapers and display profiles, and Wallpaper Engine's **command line**. See [Play in Window](Play-in-Window) and [Command line](Command-Line).
- **A native Mac app** with Liquid Glass on macOS 26, a menu bar icon (and a Dock icon if you want one), and 16 interface languages.
- **Private**: everything stays on your Mac. See [Privacy](Privacy).

<img src="images/library.jpg" alt="The Installed tab with the Details panel" width="720">

## Where it comes from

OWE is based on the open-source Open Wallpaper Engine by Haren Chen and MrWindDog. This release, by Deepratna Awale, adds the Metal scene renderer, shader translation, SceneScript, audio, the Workshop overhaul and much more. See [Legal and credits](Legal-and-Credits).

## Next steps

1. Check the [Requirements](Requirements).
2. [Install](Installing) the app.
3. Set up [Wallpaper Engine assets](Wallpaper-Engine-Assets) for scenes.
4. Get wallpapers from the [Steam Workshop](Steam-Workshop) or [import](Importing-Wallpapers) your own.

Read more (for developers): [Architecture](Architecture)

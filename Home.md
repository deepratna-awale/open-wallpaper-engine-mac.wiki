# Open Wallpaper Engine

<img src="images/app-icon-dark.png" alt="Open Wallpaper Engine app icon" width="128" align="right">

**Open Wallpaper Engine (OWE)** is a free, open-source macOS app that plays and edits Wallpaper Engine (WE) wallpapers: **scene**, **video** and **web** wallpapers, drawn with Metal, live on your desktop and in the screen saver. It is released under the GPL-3.0 licence by Deepratna Awale, and builds on the original Open Wallpaper Engine by Haren Chen and MrWindDog.

> [!NOTE]
> Open Wallpaper Engine is **not affiliated** with Wallpaper Engine or Valve. Wallpapers belong to their authors. See [Legal and credits](Legal-and-Credits).

<img src="images/live-snowy-plains.jpg" alt="The Snowy Plains scene wallpaper running on a Mac desktop" width="720">

<a href="https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/media/demo/hero.webm"><img src="images/demo-hero.webp" alt="Setting a wallpaper from the library (demo clip)" width="720"></a>

## Pick your track

| | Who it is for | Start here |
|---|---|---|
| **User Guide** | Anyone who wants to install OWE, add wallpapers and tune them | [User Guide](User-Guide) |
| **Developer Guide** | Anyone who wants to build OWE, understand how it works, or contribute | [Developer Guide](Developer-Guide) |

## Quick links

- New here? Read [What is Open Wallpaper Engine?](What-Is-Open-Wallpaper-Engine), then [Requirements](Requirements) and [Installing](Installing).
- Scenes look empty or say they need assets? Set up [Wallpaper Engine assets](Wallpaper-Engine-Assets).
- Want Workshop wallpapers? Log in with the Steam mobile app ([Steam login](Steam-Login)) and see [Steam Workshop](Steam-Workshop). SteamCMD and the Steam Web API key are no longer needed.
- Something wrong? Try [Troubleshooting](Troubleshooting) and the [FAQ](FAQ).
- Want to make or change a wallpaper? Open the [Wallpaper Editor](Wallpaper-Editor); it imports [models](Model-Import) and has a [Shader Editor](Shader-Editor) for your own effects.
- Want your wallpaper in the screen saver? See [Screen saver](Screen-Saver).
- On a laptop? See [Battery and power](Battery-and-Power).
- Scripting OWE? See [Command line](Command-Line).
- Building from source? Go to [Building and running](Building-and-Running).

## At a glance

| Wallpaper type | Status in OWE |
|---|---|
| Scene | Plays, rendered with Metal through each wallpaper's own shaders. Needs WE's assets from your Steam copy. |
| Video | Plays (MP4, MOV, M4V through AVFoundation; WebM through WebKit). HDR10 and HLG videos show in HDR on displays that can show it. |
| Web | Plays (HTML/WebGL, with user properties, folder properties, audio and Now Playing). |
| Application | **Not supported.** These are Windows programs. |

- **Requires** macOS 14 Sonoma or later on a Mac with Metal. The Liquid Glass interface appears on macOS 26.
- **Languages:** English plus 15 others. See [Languages](Languages).
- **What sets it apart:** the only macOS app that edits Wallpaper Engine scenes; Live Photo and WE Android export; WE's own shaders translated to Metal; a fully live screen saver.
- **Privacy:** no server, no analytics; it contacts Valve, openwallpaperengine.app and GitHub for app updates (no personal data; can be turned off), and an optional plugin's publisher only when you install that plugin. See [Privacy](Privacy).

## Project links

- Website: <https://openwallpaperengine.app>
- Source code: <https://github.com/deepratna-awale/open-wallpaper-engine-mac>
- Releases: <https://github.com/deepratna-awale/open-wallpaper-engine-mac/releases>

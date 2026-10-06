# Open Wallpaper Engine

<img src="images/app-icon-dark.png" alt="Open Wallpaper Engine app icon" width="128" align="right">

**Open Wallpaper Engine (OWE)** is a free, open-source macOS app that plays Wallpaper Engine (WE) wallpapers live on your desktop: **scene**, **video** and **web** wallpapers, drawn with Metal. It is released under the GPL-3.0 licence by Deepratna Awale, and builds on the original Open Wallpaper Engine by Haren Chen and MrWindDog.

> [!NOTE]
> Open Wallpaper Engine is **not affiliated** with Wallpaper Engine or Valve. Wallpapers belong to their authors. See [Legal and credits](Legal-and-Credits).

![The Snowy Plains scene wallpaper running on a Mac desktop](images/live-snowy-plains.jpg)

## Pick your track

| | Who it is for | Start here |
|---|---|---|
| **User Guide** | Anyone who wants to install OWE, add wallpapers and tune them | [User Guide](User-Guide) |
| **Developer Guide** | Anyone who wants to build OWE, understand how it works, or contribute | [Developer Guide](Developer-Guide) |

## Quick links

- New here? Read [What is Open Wallpaper Engine?](What-Is-Open-Wallpaper-Engine), then [Requirements](Requirements) and [Installing](Installing).
- Scenes look empty or say they need assets? Set up [Wallpaper Engine assets](Wallpaper-Engine-Assets).
- Want Workshop wallpapers? See [SteamCMD and Steam login](SteamCMD-and-Steam-Login) and [Steam Workshop](Steam-Workshop).
- Something wrong? Try [Troubleshooting](Troubleshooting) and the [FAQ](FAQ).
- Building from source? Go to [Building and running](Building-and-Running).

## At a glance

| Wallpaper type | Status in OWE |
|---|---|
| Scene | Plays, rendered with Metal through each wallpaper's own shaders. Needs WE's assets from your Steam copy. |
| Video | Plays (MP4, MOV, M4V through AVFoundation; WebM through WebKit). |
| Web | Plays (HTML/WebGL, with user properties, audio and Now Playing). |
| Application | **Not supported.** These are Windows programs. |

- **Requires** macOS 14 Sonoma or later on a Mac with Metal. The Liquid Glass interface appears on macOS 26.
- **Languages:** English plus 15 others. See [Languages](Languages).
- **Privacy:** no server, no analytics; it contacts Valve, GitHub for app updates (no personal data; can be turned off), and an optional plugin's publisher only when you install that plugin. See [Privacy](Privacy).

## Project links

- Website: <https://openwallpaperengine.app>
- Source code: <https://github.com/deepratna-awale/open-wallpaper-engine-mac>
- Releases: <https://github.com/deepratna-awale/open-wallpaper-engine-mac/releases>

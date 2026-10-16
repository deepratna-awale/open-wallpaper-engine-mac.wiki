# Legal and credits

Who made Open Wallpaper Engine, its licence, and its relationship to Wallpaper Engine.

## Not affiliated

> [!IMPORTANT]
> Open Wallpaper Engine is an independent, open-source macOS app. It is **not affiliated with, endorsed by or connected to Wallpaper Engine** or its developers, or to Valve. "Wallpaper Engine" is the name of a commercial application sold on Steam (<https://www.wallpaperengine.io>).

- Neither the repository nor the app contains any of Wallpaper Engine's files. The app takes the files scenes need from **the user's own copy** of Wallpaper Engine on Steam, or from an existing install the user chooses. See [Wallpaper Engine assets](Wallpaper-Engine-Assets).
- The fonts keep their own licences; their licence files come with them.
- Libraries bundled with the app keep their own licences, for example **ufbx** (MIT), which the Wallpaper Editor reads FBX and OBJ models with. The optional plugins (the Chromium engine and the Depth Map Generation model) are downloaded from their publishers only when you install them.
- **Wallpapers belong to their Steam Workshop authors** and are not part of this project.

The single place the project credits Wallpaper Engine is [`ATTRIBUTION.txt`](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/ATTRIBUTION.txt).

## Licence

Open Wallpaper Engine is free software under the **GNU General Public License v3.0** (GPL-3.0), the same licence as the original project. See [`LICENSE`](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/LICENSE).

## Credits

| Who | Role |
|---|---|
| **[Deepratna Awale](https://github.com/deepratna-awale)** | Author and maintainer of this release: the Metal scene renderer and effect pipeline, GLSL→MSL shader translation and caching, the SceneScript runtime, audio-reactive rendering, the Workshop and Downloads overhaul, placement and performance settings, Scene Edit / Export, and the logo redesign |
| **[Haren Chen](https://github.com/haren724)** | Original creator of Open Wallpaper Engine for Mac: the core app architecture (SwiftUI, video wallpaper playback, the import system, the playlist UI) |
| **[MrWindDog](https://github.com/MrWindDog)** | Maintainer of the upstream fork: new features and UI refinements |
| **[Klaus Zhu](https://github.com/klauszhu1105)** | The original app logo design (redesigned by Deepratna Awale for macOS 26's Liquid Glass icons) |
| **[Chen Chia Yang](https://github.com/Unayung)** | Scene wallpaper rendering, web wallpaper fixes, Steam Workshop integration, multi-display support, zip import |
| **1ris_W** | Chinese translation |

Contributors are also listed in [`AUTHORS.md`](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/AUTHORS.md) and on the app's About page.

## Related projects

- **[Open Wallpaper Engine for Linux](https://github.com/Unayung/simple-linux-wallpaperengine-gui)**: a PyQt6 GUI for linux-wallpaperengine, with Workshop integration and UI design ported from the macOS version.

Read more (for developers): [Contributing](Contributing)

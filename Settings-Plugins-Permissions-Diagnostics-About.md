# Settings › Plugins, Permissions, Diagnostics and About

The last four Settings tabs: optional plugins, the audio permission, diagnostic information, and the About page.

## Plugins

Plugins are optional. Nothing is downloaded or installed until you turn a plugin on or click **Install** (only the Screen Saver plugin is on by default), and these settings take effect without saving.

<img src="images/plugins.jpg" alt="The Plugins tab" width="456">

| Plugin | What it does |
|---|---|
| **Screen Saver** | Installs a screen saver that draws your wallpaper **live** while it runs, so clocks, dates and audio-reactive parts move as they do on the desktop; a video wallpaper plays its own file. Nothing is recorded. Choose Open Wallpaper Engine in Screen Saver settings (**Open Screen Saver Settings…**) to use it. Web wallpapers and WebM videos move in the screen saver only with the Chromium engine; without it they show their picture, and this row offers **Install the Chromium Engine**. If the app's background item is turned off in System Settings › General › Login Items, this row says so, with **Open Login Items Settings…**. Turning the plugin off removes the screen saver. See [Screen saver](Screen-Saver). |
| **Chromium web engine** | An optional Chromium engine for web wallpapers, downloaded on demand from the official CEF builds (cef-builds.spotifycdn.com) and checked against the version the app expects. It runs in its own process and is used only for wallpapers that need it. |
| **Depth Map Generation** | Generates depth maps on your Mac, in Scene Edit / Export and the Wallpaper Editor, for **Scene › Depth Parallax** (the whole scene shifts in depth with the pointer) and **Create Mask from Depth Map** (a layer's depth map as its **Layer Opacity** or as the mask of one of its effects), with Depth Anything V2 Small (Apache License 2.0). The model is downloaded on demand from Apple's Core ML release on Hugging Face and checked against the version the app expects. |
| **MCP Server** | Lets MCP clients control OWE on this Mac with the Model Context Protocol: list and set wallpapers, pause and resume, change the volume and user properties, play playlists, import wallpapers and open the editors. **Install** puts the `owe-mcp` command in Application Support and accepts clients while the app runs, through a local connection only your user account can open. **Copy Configuration For** copies the setup for a client; **Remove** deletes the command and closes connections. |

## Permissions

| Permission | Why |
|---|---|
| **System Audio Recording** (macOS 14.2 and later) | Needed for audio visualizers and audio-reactive scenes and SceneScript. Only system audio is read, never the screen. |
| **Screen & System Audio Recording** (before macOS 14.2) | The same; macOS exposes system audio capture through the Screen Recording permission there. |

- The row shows **Allowed** (green) or **Required** (orange).
- **Grant Access** asks macOS (disabled once granted; if it was denied before, it opens System Settings). **Open Privacy Settings** opens the right pane of System Settings. **Recheck** reads the state again.
- Audio capture starts on its own once the permission is granted; no restart is needed.
- Without it, audio-reactive wallpapers receive silence.
- Choosing an **Audio recording device** (a microphone or loopback device) in [Settings › Optimizations › Audio](Settings-General#audio) asks for the **Microphone** permission. Until it is granted, the system audio is recorded, and that row shows its own **Open Privacy Settings** button.

At launch, OWE may show an alert offering **Grant Access**, **Open Permissions Page**, **Later** or **Don't Ask Again**.

> [!NOTE]
> OWE never asks macOS on its own in the background; the system prompt appears only when you click Grant Access.

## Diagnostics

| Section | Shows |
|---|---|
| **Assets** | The path of the Wallpaper Engine assets in use, or "No assets available" |
| **Shader Compiler** | The built-in compiler (glslang and SPIRV-Cross versions). Shaders are translated from GLSL to Metal by this compiler, once, and cached. |
| **Shader Cache** | **Translated variants**: how many shader variants are cached. **Refresh** recounts. WE shaders are translated per combination of options the first time a scene uses them, then reused. |
| **Report a Problem** | **Report a Problem…** collects the app's recent log and the latest crash report into one file you can read before attaching it to a GitHub issue. See [Troubleshooting](Troubleshooting#report-a-problem). |
| **Thread Guards** | Development builds only: heavy work that ran on the main or render thread |
| **Developer** | **Log Level**: None, Errors Only (default) or Verbose. See [Troubleshooting](Troubleshooting) for reading logs. |
| **Reset** | **Reset Config › Reset** puts every tab's settings back to their defaults. Your wallpapers and library aren't touched. |

Values can be selected and copied, which is useful in bug reports.

## About

The About page (also **Open Wallpaper Engine › About Open Wallpaper Engine**) shows the app icon, name, version, a link to <https://openwallpaperengine.app>, the maintainer, Deepratna Awale, and the credits with their GitHub links: Haren Chen (original creator), MrWindDog (upstream maintainer), Chen Chia Yang (scene rendering, Workshop, multi-display), 1ris_W (Chinese i18n) and Klaus Zhu (original logo design), plus **All contributors** and the Depth Map Generation model's credit. See [Legal and credits](Legal-and-Credits).

Read more (for developers): [Audio system](Audio-System) and [Shader translator](Shader-Translator)

# Settings overview

The Settings window holds every app-wide option. Open it with **⌘,**, the gear in the main window's toolbar, or **Settings** in the menu bar menu.

## Tabs

A search field finds any setting and jumps to it.

| Tab | What it covers | Page |
|---|---|---|
| **General** | Startup, language, appearance, Dock and menu bar, lock screen and screen saver, theming, setup assistant, transitions, screenshots, hotkeys and keyboard shortcuts | [General](Settings-General) |
| **Performance** | Playback rules, the battery preset, application rules, quality presets, anti-aliasing, post-processing/HDR, texture and render resolution, effect detail, upscaling, shadows, volumetrics, FPS, particle budget, reflections, caches | [Performance](Settings-Performance) |
| **Optimizations** | Converted wallpapers, sync properties across displays, video framework and loading, audio (recording device, media blocklist), rendering options, web wallpaper devtools | [General](Settings-General#optimizations) |
| **Assets** | Wallpaper Engine assets, importing Wallpaper Engine's favourites, SteamCMD, wallpaper storage, library folders, Steam Web API key, blocked Workshop items | [Wallpaper Engine assets](Wallpaper-Engine-Assets) and [SteamCMD and Steam login](SteamCMD-and-Steam-Login) |
| **Updates** | Automatic updates, beta updates, release notes | [General](Settings-General#updates) |
| **Privacy** | What OWE keeps and contacts, the Terms of Use and Privacy Policy, reporting a security issue | [Privacy](Privacy) |
| **Permissions** | System Audio Recording (Screen Recording before macOS 14.2) | [Plugins, Permissions, Diagnostics, About](Settings-Plugins-Permissions-Diagnostics-About) |
| **Diagnostics** | Assets path, shader compiler, shader cache, log level, reset | same page |
| **Plugins** | Screen Saver, Chromium web engine, Depth Map Generation, MCP Server | same page |
| **About** | Version and contributors | same page |

## Saving

- Most settings are saved when you click **OK**. While there are unsaved edits, the window shows **Edited**.
- **Cancel**, or closing the window, discards unsaved edits.
- The **Assets** and **Plugins** tabs apply their changes at once; OK and Cancel don't cover them, nor do **Screen Saver Same as Wallpaper**, **Clear Caches…** and **Web wallpaper devtools**. The Steam Web API key is saved by its own **Check & Save** button.
- A dot marks a setting changed from its default. The **⋯** menu has **Restore Defaults of This Tab…**, **Export Settings…** and **Import Settings…**.

> [!TIP]
> **Diagnostics › Reset › Reset Config** puts every setting back to its default.

Read more (for developers): [UI, localization and settings storage](UI-Localization-and-Settings-Storage)

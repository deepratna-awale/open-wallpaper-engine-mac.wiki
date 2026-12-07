# Web wallpapers

**Web** wallpapers are HTML pages, often with WebGL, played in WebKit, or in Chromium when the optional **Chromium web engine** plugin is installed (Settings › Plugins) and a wallpaper needs it. Open Wallpaper Engine gives them Wallpaper Engine's web API, so pages that react to their properties, to audio and to the music playing work as their authors intended.

## What works

| Feature | Details |
|---|---|
| **Local files** | Pages load their own textures and assets from the wallpaper folder, so WebGL wallpapers don't render grey |
| **User properties** | Delivered through `window.wallpaperPropertyListener` (`applyUserProperties`), at load and when you change them in Details. A dropdown's value arrives with the type its author gave it (a number stays a number). |
| **Folder properties** | A folder you choose for a `directory` property hands the page its pictures (or, for a video folder, `.webm` and `.ogv` files): with `fetchall`, every matching file and then each change (`userDirectoryFilesAddedOrChanged`, `userDirectoryFilesRemoved`); with `ondemand`, a random file when the page asks (`wallpaperRequestRandomFileForProperty`). Slideshow wallpapers show your pictures this way. |
| **Chosen files** | Pages open a chosen file, and the matching files of chosen folders, as Wallpaper Engine documents (`'file:///' + path`), in WebKit and Chromium alike. Nothing else outside the wallpaper can be read. |
| **Audio** | `window.wallpaperRegisterAudioListener` receives 128 values (64 left, then 64 right, each 0…1) about 30 times a second |
| **Now Playing** | The media listeners (`wallpaperRegisterMediaStatusListener`, `…PropertiesListener`, `…ThumbnailListener`, `…PlaybackListener`, `…TimelineListener`) receive the current track and state when **Media integration support** is on; the live session needs macOS 15.4 or later |
| **Pause** | Pages are told when they are paused (`setPaused`) and have their media suspended |
| **External embeds** | Pages may embed online content such as YouTube or Vimeo |
| **Its own saved data** | Each web wallpaper keeps its own `localStorage`, cookies and caches, apart from every other web wallpaper's, in WebKit and Chromium alike. Data a web wallpaper saved before 1.0.0-beta.30 starts over once. |
| **Stays on the wallpaper** | As in Wallpaper Engine, a page can't load another website in its place: only the wallpaper's own files (and its embed page) load in the main frame, in WebKit and Chromium alike. Embedded players inside the page are unaffected. |
| **Compatibility patches** | Wallpaper Engine's own per-item compatibility patches (from its assets) are applied to the pages they are written for |

Audio needs the [System Audio Recording permission](Settings-Plugins-Permissions-Diagnostics-About) (Screen & System Audio Recording before macOS 14.2), or the Microphone permission when you choose an **Audio recording device** in [Settings › Optimizations](Settings-General#audio).

## Which engine plays it

The Details panel's **Web engine** picker sets it per wallpaper: **Automatic** plays a wallpaper in Chromium only if it uses Chromium-only features and the engine is installed, and otherwise in WebKit, which uses far less memory. **WebKit** or **Chromium** forces one. A wallpaper that uses Chromium-only features shows "Some features only available on Chromium".

## Several displays

- In the **Chromium** engine, a cloned web wallpaper loads once on the main clone display and the other displays show it; a stretched one is laid out once on the whole canvas and each display shows its part. The pointer and clicks on any display reach the page, and its sound plays once.
- In **WebKit**, each display runs its own copy of the page. Only the page on the wallpaper's **audible display** plays sound; the others are muted.

## Quality and cost

- **Texture Resolution › High Performance** in [Settings › Performance](Settings-Performance) also draws web wallpapers at half resolution, as Wallpaper Engine does.
- **Render web wallpapers at standard resolution** in [Settings › Optimizations](Settings-General#rendering) draws them at standard resolution. With both on, whichever draws fewer pixels wins.
- The **FPS** setting applies to web wallpapers too.

## Screen saver, windows and debugging

- In the [screen saver](Screen-Saver), web wallpapers move only with the Chromium engine (WebKit stops a page the screen saver covers); without it they show their picture.
- [Play in Window](Play-in-Window) plays a web wallpaper in a window once you have trusted it as a wallpaper.
- **Settings › Optimizations › Developer Tools › Web wallpaper devtools** lets you inspect pages with Safari's Web Inspector (WebKit) or Chromium's DevTools. See [Web wallpaper devtools](Web-Wallpaper-Devtools).

> [!CAUTION]
> A web wallpaper is a web page, and may load its own online content. Opening an external web page as a wallpaper shows a malware warning first. See [Importing wallpapers](Importing-Wallpapers) and [Privacy](Privacy).

Read more (for developers): [Video and web internals](Video-and-Web-Internals)

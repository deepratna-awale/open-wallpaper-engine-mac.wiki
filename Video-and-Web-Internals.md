# Video and web internals

How video and web wallpapers are played: the AVKit path, the Metal video path, WebKit for WebM, and the web wallpaper bridge. Code lives in `Video/` and `Web/`.

## Video

| Path | When | Components |
|---|---|---|
| **AVKit** | MP4, MOV, M4V with **Video Framework = Apple AVKit** (the default on a Mac without a Metal device, and the fallback without the assets) | `VideoWallpaperViewModel` (one decoding player and one audio player per video), `WallpaperAVPlayer`, `VideoWallpaperView` (each display's `AVPlayerView` shows the shared player) |
| **Metal** (experimental; the default on a Mac with Metal) | **Video Framework = Metal** | `VideoTextureStream` publishes decoded frames as Metal textures so the scene renderer draws the video, as WE draws video through its scene pipeline (a video texture on a `genericimage` material); effects and music sync apply |
| **WebKit** | A local WebM (VP8/VP9) that AVFoundation reports it can't play | `WebKitVideoPlayer`, `WebKitVideoWallpaperView`: the file opens as WebKit's media document with read access limited to its wallpaper folder, no network. Placement is styled on the `<video>`; playback state is re-applied until the document has one. Music sync applies as on the AVKit path. With the Chromium engine installed and routing web content, the same player runs in a Chromium page (`ChromiumVideoWallpaperView`). |

- **HDR video** (`VideoDynamicRange`, `VideoHDRConversion`), WE 2.8's "Scene DX11 (HDR Support)" framework: on the Metal path with Post-Processing at **Ultra (Display HDR)**, a PQ (HDR10) or HLG video decodes as linear light in half floats and reaches the display as EDR, finished by WE's `combine_video_hdr` (`SceneHDRChain`), highlights clamped at 2 × (headroom − 1) times SDR white as WE clamps them. SDR videos, and every video under the other settings, keep the 8-bit path at the same cost. The AVKit path already shows HDR video as EDR.
- **Video loading** (`VideoFileSource`, WE's `videoreadmode`): from disk, or the file read into memory once and served to AVFoundation by a resource loader (`MemoryVideoLoader`, a custom URL scheme), so loops read nothing more from the disk. On both the AVKit and the Metal path, from the next time a video opens.
- **The screen saver** draws video wallpapers live: from the desktop's running player or scene on that display when there is one (`ScreenSaverVideoSharing`, `ScreenSaverSharedScene`), else a player of its own (`ScreenSaverLiveVideo`), each new frame drawn once with the desktop's placement. Nothing is linked or copied into the screen saver's folder.
- **Music sync** (`VideoMusicSync`): zoom, tilt, saturation and pace amounts, routed so both SwiftUI and the renderer see changes at once.
- `VideoPlaybackProbe` reports how far playback advanced and frames dropped, once a second, to the render watchdog without copying frames.
- Each video wallpaper plays its sound once, however many displays show it; different wallpapers on different displays each play theirs (`WallpaperAudioRouting`).

## Web

| Component | Role |
|---|---|
| `WebWallpaperViewModel`, `WebWallpaperView` | The `WKWebView`, lifecycle, sleep/wake, pausing (`setPaused`, media suspended) |
| `WebEngineRouting` | WebKit plays web wallpapers by default; with the optional Chromium engine installed, wallpapers that use a Chromium-only API (or whose details choose it) play in Chromium (`Web/Chromium`) |
| `WebWallpaperSchemeHandler` | Serves the wallpaper's files, confined to its folder, so WebGL textures and assets load |
| `WebWallpaperPropertyBridge` | `wallpaperPropertyListener.applyUserProperties` with WE's value shapes (a combo's value keeps the type its author gave it: a number stays a number), and the audio listener's 128 values (clamped 0…1) |
| `WebDirectoryProperty`, `WebDirectoryFeed`, `WebDirectoryWatcher` | WE's `directory` user property: with `fetchall`, every matching file of the folder and its subfolders through `userDirectoryFilesAddedOrChanged`, then changes (FSEvents) and `userDirectoryFilesRemoved`; with `ondemand`, `wallpaperRequestRandomFileForProperty`. Only WE's file types count (images, or `.webm` and `.ogv` for a video folder). |
| `WebUserFiles` | Pages open a `file` property's file and a chosen folder's files as WE documents (`'file:///' + path`); a start script points such URLs at `owe-wallpaper://local/.owe-user-files/<path>`, which serves only the chosen file and the matching files of chosen folders, in both engines |
| `WebDevtools` | Settings › Optimizations › Developer Tools, session only: WebKit pages `isInspectable` for Safari; Chromium started with `remote_debugging_port` 9222 on `127.0.0.1` (its pages reopen in a new helper when switched). See [Web wallpaper devtools](Web-Wallpaper-Devtools). |
| `WebWallpaperMediaBridge` | `wallpaperRegisterMedia…Listener` and `window.wallpaperMediaIntegration`, in WE's shapes (status, properties, thumbnail, playback, timeline) |
| `WebPageAudio` | Mutes pages on non-audible displays |
| `WebHeartbeatGate` | Pages post heartbeats to the watchdog only while visible and playing, since WebKit throttles hidden pages' timers |
| `WebCompatPatches` | Applies WE's own compatibility patches (from the assets' `zcompat`) to the Workshop items they are written for |

In WebKit each display keeps its own page (a `WKWebView` can't be in two windows). In Chromium a cloned or stretched page (or WebM video) loads once, on the main clone display or laid out on the whole stretch canvas, and the other displays show a `WebPageMirrorView` fed the browser's IOSurface frames (`WebPageMirroring`, `WebPageMirrorRegistry`); the pointer and clicks on any display reach the page, and its sound plays once. On two displays that measured about 40 % less CPU and GPU and 130 to 380 MB less memory. Only the audible display's page plays sound.

**Half resolution.** Texture Resolution's **High Performance** also draws web wallpapers at half the display's scale in each direction, as WE starts its web renderer with `-halfresolution` for that setting only (`WebWallpaperView.pixelsPerPoint`), in WebKit and Chromium. With *Render web wallpapers at standard resolution* also on, whichever draws fewer pixels wins.

**Play in Window** runs a web wallpaper on its own page in an ordinary window, which takes the mouse and keyboard directly, once the wallpaper has been trusted.

With **Adjust Menu Bar Color** on, a snapshot of the page is set as the macOS desktop picture of its display, so the menu bar tint matches.

User guide: [Video wallpapers](Video-Wallpapers) and [Web wallpapers](Web-Wallpapers)

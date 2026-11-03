# Architecture

A summary of [`docs/architecture.md`](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/architecture.md): how Open Wallpaper Engine is divided into modules, which way dependencies point, how a scene flows from files to pixels, and how one wallpaper runs on several displays.

## Big picture

```
┌──────────────────────── App shell (SwiftUI/AppKit) ────────────────────────┐
│ App/  Library/  Workshop/  Settings/  UI/            (views + view models) │
└───────────────┬───────────────────────────────┬────────────────────────────┘
                │ WEWallpaper                    │
      ┌─────────▼─────────┐  ┌─────────────┐  ┌──▼──────────┐
      │ Scene/  (engine)  │  │ Video/      │  │ Web/        │
      │  Format  → Values │  │ AVPlayer +  │  │ WKWebView + │
      │  Shaders → Render │  │ music sync  │  │ WE web API  │
      │  Scripting, Audio │  └──────┬──────┘  └─────────────┘
      └─────────┬─────────┘         │
                └──────────┬────────┘
                    ┌──────▼──────┐
                    │ Audio/      │  system capture (process tap or SCK), item taps
                    └─────────────┘
Core/  logging, diagnostics, settings store, asset locations: usable by everything above
```

**Dependency direction:** arrows point down only. `Scene/` never references `UI/`, `Library/`, `Settings/` views or `AppDelegate`. `Core/` depends on nothing else in the app. The engine (`Scene/`, `Audio/`, `Core/`) is meant to become a local Swift package later, so it can be unit-tested and run headless; the rules make that a move, not a rewrite.

## Targets

| Target | What it is |
|---|---|
| `OpenWallpaperEngine.framework` | All of the app's code (the folders below) with the packages it uses (ShaderToolchain, Sparkle, OWEEditor, OWEControlProtocol, OWETheming), embedded once in `Contents/Frameworks` |
| **Open Wallpaper Engine.app** and **Wallpaper Editor.app** (in `Contents/Helpers`) | Small executables running the framework (`AppMain.run()`); the bundle id says which app it is |
| **owe-mcp** (in `Contents/Helpers`) | The MCP Server plugin's command-line server, linking only `Packages/OWEControl` |
| **Open Wallpaper Engine.saver**, **OpenWallpaperEngineSaverExtension.appex**, **owe-saver-broker** | The classic screen saver, the screen saver extension and its broker (the last two in Release builds only) |
| **owe-chromium-helper** | The XPC service that runs the optional Chromium engine (CEF); CEF never runs in the app |
| `OpenWallpaperEngineTests` | Tests, hosted in the app |

## Modules

| Folder | Responsibility |
|---|---|
| `Core/` | Logging (`OWELog`, signposts, frame metrics), the settings model and store, the WE assets location, the Objective-C exception catcher, the instance registry, the Keychain (in memory for an isolated copy), caches (`Core/Caches`: last use, leases on what is in use, the sweeper that expires entries unused for 60 days, macOS's Metal shader cache of the app) |
| `Scene/Format/` | Decode WE files into plain Swift models, with no side effects: `scene.json`, `project.json`, `effect.json`, materials, models, particles, `.pkg`, `.tex` |
| `Scene/Values/` | Resolve every dynamic value the same way: literal, `{"user":…}`, `{"user":{"name","condition"}}`, `{"script":…}`, `{"animation":…}` |
| `Scene/Shaders/` | One translation path for every shader: the HLSL front end (`FrontEnd/`), then GLSL → SPIR-V → MSL; reflection, the variant cache, the pipeline archive, engine combos |
| `Scene/Rendering/` | Metal: layers, the effect pass graph, render targets, text, particles, models, lights, the camera |
| `Scene/Scripting/` | The SceneScript runtime (JavaScriptCore), one per wallpaper instance on its own thread; `Host/` ties it to the renderer |
| `Scene/Loading/` | Turns a wallpaper into render content: loads, resolves and builds |
| `Scene/Sound/` | Sound layers, mixing and spatialisation |
| `Scene/UI/` | Scene-specific SwiftUI (Scene Edit / Export and the isolated sessions its export modes edit, user properties); the only scene files allowed to import SwiftUI views |
| `Audio/` | System audio capture with a restart lifecycle, per-player taps, the spectrum; one producer, many consumers |
| `Video/`, `Web/` | Each type's player, view, view model and features |
| `Library/` | The library model, import paths, playlists, installed listing and Installed folders, property scopes, display layouts |
| `Workshop/` | The Steam login and `owe-steam-helper` client, the Workshop API, downloads, subscriptions and favourites, dependencies, the assets installer |
| `Installs/` | What the on-demand installs share (the Chromium engine, the depth model): pinned files checked by SHA-256, staged, renamed into place |
| `Settings/`, `UI/`, `App/` | Settings pages; the main window and shared components; entry point, `AppDelegate`, windows, menus, playback monitoring, safe restart, the command line (`App/Launch/CommandLineControl*`), Play in Window (`App/PlayInWindow`), New Wallpaper (`App/NewWallpaper`), transitions |
| `Editor/`, `Packages/OWEEditor` | The Wallpaper Editor: the app's side (window, draft, sync) and a package of three modules, `OWESceneEditing` (Foundation only), `OWEInspectorKit` and `OWEEditor` (views), which depends on nothing in the app |
| `ScreenSaver/` | The screen saver plugin, its layout plan and the live screen saver (`ScreenSaver/Live/`) |
| `MCP/`, `Packages/OWEControl`, `MCPServer/` | The MCP Server plugin: the control socket and request groups, and the `owe-mcp` server |
| `Theming/`, `Packages/OWETheming` | Settings › General › Theming: macOS's colours from the wallpaper's |
| `LivePhoto/`, `AndroidExport/`, `DepthMaps/` | iPhone & iPad export, Android export with Send over Wi-Fi, the Depth Map Generation plugin |

Each view model lives next to its view. No Wallpaper Engine files ship in the repository or the app; `Core/WallpaperEngineAssets` resolves them at run time (see [Assets system](Assets-System)).

## Scene data flow

1. **Load.** `Scene/Format` decodes `project.json`, `scene.json` (from disk or the `.pkg`, with the Wallpaper Editor's overlay and Scene Edit / Export's edits applied, `ScenePreparation`), then models, materials, effects and textures.
2. **Resolve.** `Scene/Values` binds user properties (per wallpaper), scripts and animations to typed values. Every `{"user": …}` of every document the build reads is recorded in the scene's `UserPropertyBindingTable` as `uniform`, `object` or `structural`, so a property change updates a constant, updates an object or rebuilds that object alone. Texture variants (`TEXVariantResolver`) and Texture user properties (`SceneUserTexture`) are structural bindings too. Nothing downstream reads raw JSON.
3. **Build.** `Scene/Loading` produces the render content: an ordered layer list in authored order, each layer with its parent transform, effect pass graph (a pass, bind or FBO with `conditions` is kept only when the pass's combos meet them, in WE's equal form or its 2.x `ge`/`gt`/`le`/`lt` form), and text, particle and sound state.
4. **Render.** `Scene/Rendering` executes the pass graph each frame through translated WE shaders, with uniforms from reflection, built-ins (`g_Time`, resolutions, pointer, audio spectrum) and resolved constants.
5. **Script.** `Scene/Scripting` runs once per frame on its own thread. Scripts read and write a shared object table; the renderer feeds it the drawn values before the frame and draws what scripts wrote after it.

Details: [Scene pipeline](Scene-Pipeline).

## Wallpaper instances

A wallpaper runs **once**, however many displays show it with the same user properties.

- **Registry.** `WallpaperInstanceRegistry` holds running instances keyed by `WallpaperInstanceKey` (folder, file, type and the property store). Each display holds a `WallpaperInstanceLease`; an instance stops one main-queue turn after the last release, so a rebuilt display takes hold again first.
- **Properties per display.** Each display has its own store (`SceneUserProperties.<identity>.display.<id>`), started from the shared one. "Sync properties across displays" makes every display use the shared store. `WallpaperPropertyGroups` regroups displays whose stores are equal into one instance.
- **Scenes.** `SceneWallpaperInstance` owns the loader, one `SceneMetalRenderer` and the observers. Each display is a `SceneWallpaperPresenter` with its own `MTKView`. With several displays, the one with the highest frame rate drives: the frame renders once at the largest target any display needs, then each display presents it at its own size and placement.
- **AVKit videos.** One player per video; each display's view shows it.
- **Web.** A `WKWebView` can't be in two windows, so each display keeps its page in WebKit. In Chromium a clone or stretch loads the page once, on the source display, and the other displays mirror its frames (`WebPageMirrorView`). Only the audible display's page plays sound.
- **Sound** (`WallpaperAudioRouting`) plays once per running wallpaper.
- **The watchdog** gets one frame time per rendered frame of an instance.

## Wallpaper Editor

The editor is an app of its own inside the app (`Contents/Helpers/Wallpaper Editor.app`, launched with `--wallpaper-editor <folder>`); it starts none of the main app's launch services. It edits a **draft** (`WallpaperEditorDraft`): the overlay as edited and the user properties in an isolated store, written as they change, so a crash keeps them. Only the canvas runs the draft; File › Save commits it and every running instance reloads. Edits are an overlay per wallpaper (`<supportDirectory>/editor/<identity>.json`) with the files the editor added beside it (`<identity>.assets`, `EditorAssetStore`), never written into the wallpaper. The [Wallpaper Editor](Wallpaper-Editor) page lists its tools; the repository's `docs/architecture.md` names the types behind each (gizmos, effect gizmos, editable effects and the shader editor, the image and model importers, image tools, project tools, thumbnails, stats, New Wallpaper).

## Command line and Play in Window

The executable started with `--control <command>` (or WE's `-control`) parses it (`CommandLineControlRequest`), hands it to the running app as a distributed notification named for its isolation (`CommandLineControlChannel`) before any Metal or app lifecycle starts, waits for the answer and exits. In the app, `CommandLineControlListener` runs it through the MCP Server's `AppControlModel` and the app's own models. Play in Window (`App/PlayInWindow`) keeps its windows by name for it. See [Command line](Command-Line).

## Lock screen and screen saver

- **Desktop pictures** (`DesktopPictureSync`): each display's picture is a picture of what it shows, written under a new name each time (macOS's wallpaper agent caches by URL and size), the newest four per display kept.
- **Live screen saver** (`ScreenSaver/Live/`): nothing is recorded. While an Open Wallpaper Engine saver shows, the app draws each loop of the layout plan into a ring of IOSurfaces: a scene by its own renderer or lent from the desktop's running instance, a video from the desktop's player or one of its own, a web page or WebM video through Chromium. `ScreenSaverFramePublisher` lists the rings in `live.json` and stamps each frame.
- **Two savers**: the classic `.saver` reads global IOSurfaces and Darwin notifications; the extension (Release builds) gets the surfaces over XPC through the `owe-saver-broker` background item, which also launches the app when a saver shows during a real session.

Details: the repository's [docs/screen-saver.md](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/screen-saver.md); user guide: [Screen saver](Screen-Saver).

## Invariants

- **WE semantics, not approximations.** WE's shaders and effect definitions are the reference.
- **Per-wallpaper state.** State belongs to an instance, never to a process-wide singleton.
- **Loud failure.** Failures are logged once, with the wallpaper, layer and reason.
- **Honest caches.** Everything derived is keyed on its inputs and the version of the code that produced it.

See also [Contributing](Contributing) and [WE-fidelity principles](WE-Fidelity-Principles).

User guide: [What is Open Wallpaper Engine?](What-Is-Open-Wallpaper-Engine) and [Displays and playback rules](Displays-and-Playback-Rules)

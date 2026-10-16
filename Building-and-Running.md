# Building and running

How to build Open Wallpaper Engine from source, run it without touching your real data, and point it at test assets and libraries.

## Prerequisites

| Requirement | Version |
|---|---|
| macOS | 14 or later to run the app; building needs Xcode 26's requirements |
| Xcode | **26.3 or newer** (the macOS 26 SDK, which Liquid Glass needs). CI and releases use 26.3. |
| Command Line Tools | Installed |

Nothing else: glslang and SPIRV-Cross are built from source in `Vendor/ShaderToolchain` as a local Swift package, and ufbx (the Wallpaper Editor's FBX and OBJ loader) in `Vendor/ufbx`. The first build fetches the Sparkle Swift package; builds from source don't check for updates. No Wallpaper Engine files are in the repository.

## Build

```sh
git clone https://github.com/deepratna-awale/open-wallpaper-engine-mac.git
cd open-wallpaper-engine-mac
open OpenWallpaperEngine.xcodeproj
```

- Scheme: **OpenWallpaperEngine**. Press ⌘R.
- The app's deployment target is macOS 14.0; the bundle ID is `app.openwallpaperengine`.

### Signing

- **Debug and Release builds sign with *Apple Development*.** macOS ties the audio-capture grant (System Audio Recording, or Screen Recording before macOS 14.2) to the signature, and ad-hoc signing loses it on every rebuild.
- Not on the project's team? Set your own team in *Signing & Capabilities* and **don't commit** that change. "Sign to Run Locally" also works, at the cost of re-granting audio access after rebuilds.
- Release signing (Developer ID, notarization) happens in CI; see [Releasing](Releasing).

### Entitlements

Not sandboxed; `cs.allow-jit` (JavaScriptCore for SceneScript), audio input (the audio recording device in Settings › Optimizations › Audio, which asks for the Microphone permission), network client, user-selected files, Downloads read-only, the Photos library. ScreenCaptureKit audio is a privacy (TCC) prompt, not an entitlement.

### Screen saver extension

Only Release builds (`OWE_EMBED_SCREEN_SAVER_EXTENSION`, the app target's "Embed Screen Saver Extension and Broker" phase) carry the screen saver extension, its broker and the broker's launch agent. Xcode registers every app it builds, so a Debug copy's extension would show as another Open Wallpaper Engine screen saver in System Settings. Debug builds keep the classic saver. To test the extension, `Scripts/build-saver-lab.sh <out>` builds a lab saver and a development app with both, without installing or registering anything; the steps are in the repository's [docs/screen-saver.md](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/screen-saver.md#testing-it-lab-build).

## Assets for development

Scenes need WE's assets. Either:

- run the app and use **Settings › Assets** with your Steam account, or
- copy them from a local WE install with the helper:

```sh
Scripts/fill-assets-cache.sh <WE install or its assets dir> [destination]
```

The destination defaults to the app's cache in the default storage folder (`~/Documents/Open Wallpaper Engine/.owe-assets`). Point it at a folder of your own and set `OWE_ASSETS` to it to run the asset-dependent tests. **Nothing it copies may be committed.** See [Assets system](Assets-System).

## Isolated state

Every build shares the bundle ID, so a development copy would read and **overwrite** your real playlists, per-screen wallpapers and safe-restart sentinel. Launch development copies **isolated**:

```sh
OWE_ISOLATED_STATE=shots "<build>/Open Wallpaper Engine.app/Contents/MacOS/Open Wallpaper Engine" \
  -CustomWallpapersDirectory <library>
```

or pass `-OWEIsolatedState <tag>`. An isolated copy uses:

| Store | Isolated location |
|---|---|
| Defaults | the suite `app.openwallpaperengine.isolated.<tag>` |
| Application Support, Caches | `Open Wallpaper Engine (isolated <tag>)` |
| Keychain services | under `app.openwallpaperengine.isolated.<tag>`, held in memory only: the Steam Web API key and the steamcmd account name never reach the keychain, so a copy never waits on a keychain prompt |
| Metal shader cache, temporary folder | apart from the app's, so they never fill the user's |
| Command line (`--control`) | takes commands only from a command line started with the same tag |

Launch arguments (`-Key value`) still override defaults in the isolated suite, e.g. `-CustomWallpapersDirectory <path>`. Under XCTest the app isolates itself with the tag `tests`. `AppStorageIsolationTests` guards this.

To drive a running development copy from a script, use the [command line](Command-Line) with the same `OWE_ISOLATED_STATE` tag.

> [!WARNING]
> Never launch a development copy (screenshots, smoke runs, automated runs) against the real domain.

## Useful environment variables

| Variable | Use |
|---|---|
| `OWE_ISOLATED_STATE` | Isolate state, as above |
| `OWE_ASSETS` | Assets folder (or WE install) for tests |
| `OWE_LIBRARY` | Wallpaper library root(s) for library tests |
| `OWE_STEAMCMD_SEARCH_ROOT` | Pretend no SteamCMD is installed, to try the installer |

The full list is on [Environment variables](Environment-Variables).

## Logs while developing

Debug builds log at `.info` and above. Use `/usr/bin/log` (a bare `log` may be shadowed by your shell):

```sh
/usr/bin/log stream --predicate 'subsystem == "app.openwallpaperengine"' --level debug
```

Shaders the compiler rejected are written to `~/Library/Caches/app.openwallpaperengine/FailedShaders` (an isolated copy uses `~/Library/Caches/Open Wallpaper Engine (isolated <tag>)/app.openwallpaperengine/FailedShaders`).

User guide: [Installing](Installing)

# Troubleshooting

Fixes for the most common problems, how safe restart works, how to read OWE's logs, and how to report a bug.

## A scene says it needs assets, or looks empty

Scenes need Wallpaper Engine's assets from your Steam copy.

1. Open **Settings › Assets** (or **Set Up Assets…** in the menu bar menu).
2. Check **Status**. If it says **Missing**, click **Install from Steam** (log in on the Workshop tab first) or **Choose Folder…**.
3. After moving your [storage folder](Wallpaper-Storage), install the assets again if needed.

See [Wallpaper Engine assets](Wallpaper-Engine-Assets).

## A wallpaper won't play

| Symptom | Likely cause | What to try |
|---|---|---|
| Application wallpaper does nothing | `application` wallpapers are Windows programs | Not supported |
| A Workshop scene renders partly | Missing Workshop **dependencies** | Details › **Download All** |
| A scene draws wrong or not at all | An unsupported feature, a shader that failed to translate | Check the logs (below) and [report it](#reporting-a-bug) |
| A web wallpaper is blank or grey | The page needs online content, or its own scripts fail | Check your connection; see the logs in the `Web` category, or inspect the page with [web wallpaper devtools](Web-Wallpaper-Devtools). Try the other engine with Details › **Web engine**. |
| The wallpaper was skipped at launch | Safe restart (below) | Retry from the notice or apply it again |
| A display shows **Wallpaper Not Found** (dark in Dark Mode) | The display has no wallpaper: none was chosen yet, the one it showed was deleted or unsubscribed, or safe restart skipped it | Choose a wallpaper for the display |
| A link or button in a web wallpaper does nothing | The page tried to open another website; pages stay on the wallpaper, as in Wallpaper Engine | Nothing to fix: open the site in your browser |

## Black screen or no wallpaper

- Open **Displays** and check the display is **Enabled** and has a wallpaper.
- Check the [playback rules](Displays-and-Playback-Rules): **Stop (free memory)** hides a display's wallpaper while the rule applies (e.g. on battery or a fullscreen app).
- Check that **Pause** or **Stop Wallpapers** in the menu bar menu isn't on.
- After an unclean exit, the previous wallpapers are **not** restored automatically (see safe restart).
- A scene without assets shows that it needs them.
- Wallpapers pause while the screen is locked and play again when you unlock.

## Audio-reactive wallpapers don't move

- Grant **System Audio Recording** (Screen & System Audio Recording before macOS 14.2) in [Settings › Permissions](Settings-Plugins-Permissions-Diagnostics-About), then click **Recheck**. No restart is needed.
- Without the permission, wallpapers receive silence.
- Something must actually be playing on the Mac.
- If you chose an **Audio recording device** in Settings › Optimizations › Audio, grant the **Microphone** permission (until then the system audio is recorded) and check the device is connected. **Recording volume** at 0 silences the wallpapers; 50 is normal.

## Now Playing shows nothing

- Turn on **Media integration support** in [Settings › Optimizations](Settings-General#optimizations).
- Check that the app playing isn't in the media blocklist below that setting.
- The live session needs macOS 15.4 or later.

## The screen saver is black or shows a still

- Check the **Screen Saver** plugin is on in [Settings › Plugins](Settings-Plugins-Permissions-Diagnostics-About), and that Open Wallpaper Engine is chosen in System Settings' screen saver settings.
- Until the first live frames come, each display shows its lock-screen picture. When the app isn't running, the screen saver starts it in the background through its background item; if Settings › Plugins › Screen Saver says the background item is off, turn it on in System Settings › General › Login Items.
- Web wallpapers and WebM videos move in the screen saver only with the Chromium engine.

See [Screen saver](Screen-Saver).

## Disk space

- **Settings › Performance › Caches › Clear Caches…** deletes the caches except what is in use. See [Wallpaper storage](Wallpaper-Storage#caches-and-disk-space).
- **Settings › Optimizations › Converted Wallpapers › Reclaim Now** removes original packages that are no longer needed.

## Performance

| Symptom | Try |
|---|---|
| Fans, heat, battery drain | Lower **FPS**; keep **Render Resolution** at Your Display or turn on **Upscaling**; move **Quality ↔ Efficiency** toward Efficiency; turn on **On battery: use a lower quality preset**; add battery/fullscreen [playback rules](Displays-and-Playback-Rules). See [Battery and power](Battery-and-Power). |
| One scene is slow | Keep **Effect Detail** at Match Display; set **Texture Resolution** to High Performance; lower **Volumetrics**, **Post-Processing** or the **Particle Budget** |
| The first load of a scene is slow | Shaders are translated the first time a scene uses them, then cached. Later loads are fast. |
| Several displays | One wallpaper on several displays with the same properties renders once; different properties run separately |

See [Settings › Performance](Settings-Performance).

## Safe restart

OWE protects you from a wallpaper that crashes, hangs or bogs down the Mac:

- While wallpapers are showing, OWE keeps a note of them, cleared on a clean quit. If the app didn't quit cleanly, those wallpapers **are not restored** at the next launch, the playlist stays paused, and a **notice** at the top right offers **Retry** or **Dismiss**.
- A wallpaper behind **two unclean exits in a row** is **flagged**: its tile shows a warning triangle, applying it asks first, and playlists skip it.
- A **watchdog** unloads the showing wallpapers when the app stays badly degraded (the main thread stalls, or frame times stay very slow), before you would have to force-quit.
- A **shader** whose translation hung or crashed the app is skipped on later launches, while every other shader still translates.

## Steam login and download problems

SteamCMD and the Steam Web API key are deprecated and no longer used (since 1.0.0-beta.13); the Steam mobile app login replaces both. Old SteamCMD advice doesn't apply.

| Problem | Try |
|---|---|
| The QR code never logs in | Scan it from **Steam Guard** in the Steam mobile app, signed in to the right account; or log in with your account name and password |
| "That code didn't work. Try again." | Enter the newest Steam Guard code |
| "This Steam account can't download Wallpaper Engine items." | The account doesn't own Wallpaper Engine; log out and use the one that does |
| "Log in to Steam to download." | Log in in the Workshop tab, Settings › Assets › Steam Login, or the setup assistant |
| Asked to log in again, or downloads fail after months | The login ended (about 200 days) or Steam refused it (password change, device removed): **Log In Again** |
| Downloads fail "isn't connected" | Connect the storage drive, or choose another [storage folder](Wallpaper-Storage) |
| A download fails | The Downloads tab shows Steam's message on the failed row; **Retry download**, or **Retry All Failed** |

More in [Steam login](Steam-Login).

## Report a Problem

The quickest way to report a crash, hang or anything odd is **Help › Report a Problem…** (also in **Settings › Diagnostics**). After the app crashes, hangs and is force-quit, or the Mac loses power, the next launch offers it too, on the notice that says the app restarted.

- The window shows a plain-text report: your Mac's model and macOS version, the app version, what happened, the wallpapers that were showing, the crash report macOS saved, and the app's own log from just before it ended (**Last Run**) or from now (**This Run**).
- Your **user name, your Mac's name, your home folder** (paths become `~/…`), email addresses and the per-Mac identifiers in crash reports are **taken out** before you see it. Wallpaper titles and Workshop IDs stay, because they are what the report is for.
- You read it first. **Copy** and **Save…** do what they say; **Report on GitHub…** saves it, selects the file in Finder and opens a filled-in bug report, so you only drag the file into the issue.
- **Nothing is sent by the app.** The report leaves your Mac only when you attach it.

The app's log behind it is kept on disk, so it survives a crash: `~/Library/Caches/app.openwallpaperengine/Logs/current.log` for this run and `previous.log` for the last one (each up to about 2 MB). It holds the app's lifecycle and error messages, never per-frame detail, and only while **Log Level** isn't None.

## Reading the logs

OWE writes to the macOS unified log under the subsystem `app.openwallpaperengine`. Categories include `SceneVM`, `SceneScript`, `AudioCapture`, `ShaderTranslator`, `Import`, `Workshop`, `TEXParser`, `Perf`, `App`, `Library`, `Web`, `Settings` and `UI`.

1. For more detail, set **Settings › Diagnostics › Developer › Log Level** to **Verbose** (errors are always logged).
2. In Terminal, stream the log. Use the full path `/usr/bin/log`, because some shells define their own `log` command:

```sh
/usr/bin/log stream --predicate 'subsystem == "app.openwallpaperengine"' --level debug
```

3. Or look back over the last ten minutes:

```sh
/usr/bin/log show --last 10m --predicate 'subsystem == "app.openwallpaperengine"' --info --debug
```

Add `AND category == "ShaderTranslator"` (or another category) to narrow it.

> [!TIP]
> When a shader fails to translate, OWE writes the source the compiler rejected to `~/Library/Caches/app.openwallpaperengine/FailedShaders`, one file per shader and stage. Attach those files to a bug report.

## Reporting a bug

The easiest way is [Report a Problem](#report-a-problem): **Report on GitHub…** opens a filled-in bug report and gives you the file to attach. Otherwise, open an issue at <https://github.com/deepratna-awale/open-wallpaper-engine-mac/issues> with:

- your macOS version and Mac model;
- the OWE version (Settings › About);
- the wallpaper's **Workshop ID** or a link (don't attach Wallpaper Engine's own files);
- what you expected and what happened, with a screenshot if possible;
- the problem report, or the relevant log lines, and, for shader problems, the files from `~/Library/Caches/app.openwallpaperengine/FailedShaders`;
- the values from **Settings › Diagnostics**.

Read more (for developers): [Testing](Testing) and [WE-fidelity principles](WE-Fidelity-Principles)

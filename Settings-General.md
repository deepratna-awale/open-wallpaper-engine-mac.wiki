# Settings › General

The General tab holds startup, language, storage, Steam, privacy, updates, appearance, display, audio, video, advanced and developer options.

![The General tab](images/settings-general.jpg)

## Automatic Startup

| Option | Default | What it does |
|---|---|---|
| **Start with macOS** | Off | Registers OWE as a login item |

## Basic Setup

| Option | What it does |
|---|---|
| **Language** | **Follow System**, or one of 16 languages shown in their own names. A new language takes effect the next time OWE opens. See [Languages](Languages). |

## Wallpaper Storage

Shows the storage folder, with **Choose...** and (for a custom folder) **Use Default Location**. A warning appears when the folder's drive isn't connected. See [Wallpaper storage](Wallpaper-Storage).

## Converted Wallpapers

| Option | What it does |
|---|---|
| **Remove original packages after conversion** | Removes a wallpaper's original package once it has rendered from its unpacked files, reported no conversion warnings, and no other wallpaper depends on it |
| **Reclaim Now** | Does that immediately and reports how many packages were removed |

See [Importing wallpapers](Importing-Wallpapers).

## Steam Web API Key

Needed to browse and search the Workshop. Enter it and click **Check & Save**; it is checked with Steam and stored in your Keychain. **Replace…** and **Remove** manage a saved key. Get one at <https://steamcommunity.com/dev/apikey>. See [Steam Workshop](Steam-Workshop).

## Privacy

A short statement of what OWE keeps and contacts. See [Privacy](Privacy).

## Updates

Open Wallpaper Engine updates itself with Sparkle. Updates are signed, listed on GitHub Pages and downloaded from GitHub Releases; no personal data is sent.

- **Update automatically** (on by default): checks, downloads and installs updates by itself. An update installs when you quit, when you've been away from the Mac for 10 minutes, or within a day, with a quick relaunch that restores your wallpapers.
- **Automatically check for updates** (shown when Update automatically is off): checks on its own and asks before installing. Turn it off too and the app never checks unless you ask.
- **Receive beta updates** (off by default; on by default when the running build is itself a pre-release): also offers pre-releases (`vX.Y.Z-alpha.N`, `-beta.N`, `-rc.N`).
- **Last checked** and **Check Now**. **Check for Updates…** is also in the app menu and the menu bar menu.
- The setup assistant's Privacy step has **Keep Open Wallpaper Engine up to date automatically**.

Builds without the update signing key (Debug and local builds from source) don't check for updates.

## macOS

| Option | Default | What it does |
|---|---|---|
| **Adjust Menu Bar Color** | On | Sets a snapshot of the running wallpaper as the macOS desktop picture, so the menu bar's tint matches the wallpaper |

## Appearance

| Option | Choices | Default |
|---|---|---|
| **Theme** | Light, Dark, Auto | Auto (follows macOS) |

## Displays

| Option | Default | What it does |
|---|---|---|
| **Sync properties across displays** | Off | Off: a wallpaper on several displays keeps each display's properties, as Wallpaper Engine does. On: one set of properties applies to every display. See [Displays and playback rules](Displays-and-Playback-Rules). |

## Audio

| Option | Default | What it does |
|---|---|---|
| **Audio Output** | On | Off silences every wallpaper |
| **Reload when changing output device** | – | Shown but not available yet |
| **Media integration support** | On | Lets wallpapers read the title, artist and album cover of the music playing now (Now Playing) |

## Video

| Option | Choices | Default |
|---|---|---|
| **Video Framework** | Apple AVKit, Metal (effects apply to video) | Apple AVKit |

Metal draws video through the scene renderer so effects and music sync apply to it. **Experimental.** See [Video wallpapers](Video-Wallpapers).

## Advanced

| Option | Status |
|---|---|
| **Process Priority** (Normal, Below Normal) | Shown; not in use yet |
| **Pause when VRAM is exhausted** | Shown; not in use yet |
| **Restart after crashing** | Shown; not in use yet |

## Developer

| Option | Choices | Default | What it does |
|---|---|---|---|
| **Log Level** | None, Errors Only, Verbose | None | How much the app writes to the system log. Errors are always logged; **Verbose** adds debug detail and per-frame metrics. See [Troubleshooting](Troubleshooting) for reading logs. |

## Reset

**Reset Config › Reset** returns every setting to its default. Click **OK** to keep the reset.

Read more (for developers): [UI, localization and settings storage](UI-Localization-and-Settings-Storage)

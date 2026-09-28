# Privacy

Open Wallpaper Engine keeps everything on your Mac. It has **no server**, collects **no data or analytics**, and it contacts only **Valve** and, for app updates, **GitHub**, without sending personal data.

## What stays on your Mac

Everything OWE saves: your settings, library, caches and SteamCMD's login.

| Data | Where it is kept |
|---|---|
| Settings, playlists, display assignments, wallpaper properties | The app's preferences |
| Wallpapers, Workshop downloads, the assets copy | The [storage folder](Wallpaper-Storage) |
| Shader cache | Your Caches folder |
| Steam **account name** and **Steam Web API key** | The macOS **Keychain** |
| SteamCMD's login token | SteamCMD's own folder, managed by SteamCMD |

## Who OWE talks to

| Contact | When | Why |
|---|---|---|
| **Steam** (Valve) | When you use the Workshop or install assets | Search, item details, author profiles, downloads (through SteamCMD) |
| **Valve's server** | When SteamCMD needs installing | Downloading SteamCMD |
| **GitHub** | When the app checks for updates (unless turned off) | Reading the update feed (appcast) on GitHub Pages and downloading signed updates from GitHub Releases. No personal data is sent |

That's all. Update checks can be turned off in [Settings › General › Updates](Settings-General#updates); builds from source never check. Web wallpapers are web pages and **may load their own online content**; that traffic is the wallpaper's, not OWE's.

## Your Steam login

> [!IMPORTANT]
> Your Steam **password and Steam Guard code go straight to SteamCMD**, Valve's official tool. OWE **never stores, logs or sends them anywhere else**. It remembers only your **account name**, to reuse SteamCMD's saved login.

- You can avoid typing your password into OWE entirely by [logging in via Terminal](SteamCMD-and-Steam-Login).
- The Steam Web API key is checked with Steam, kept in your Keychain, and sent to Steam only in a request header, never in a URL.

## Permissions

- **Screen & System Audio Recording** is used only to capture system **audio** for audio-reactive wallpapers. OWE asks for it only when you click Grant Access.
- **Now Playing** reads the current track locally from macOS, only while **Media integration support** is on.
- File access: OWE reads the folders you choose to import or store wallpapers in.

Read more (for developers): [Workshop and Steam integration](Workshop-and-Steam-Integration)

# Privacy

Open Wallpaper Engine keeps everything on your Mac. It has **no server**, collects **no data or analytics**, and it contacts **Valve**, **GitHub** for app updates, and the publisher of an optional plugin only when you install it, without sending personal data.

## What stays on your Mac

Everything OWE saves: your settings, library, caches and your Steam login.

| Data | Where it is kept |
|---|---|
| Settings, playlists, display assignments, wallpaper properties | The app's preferences |
| Wallpapers, Workshop downloads, the assets copy | The [storage folder](Wallpaper-Storage) |
| Shader cache | Your Caches folder |
| The app's recent log (for [Report a Problem](Troubleshooting#report-a-problem)) | `~/Library/Caches/app.openwallpaperengine/Logs`, this run and the last; never sent anywhere |
| Steam login (**account name**, SteamID and Steam's **sign-in token**) | The macOS **Keychain** |

## Who OWE talks to

| Contact | When | Why |
|---|---|---|
| **Steam** (Valve) | When you use the Workshop or install assets | Search, item details, author profiles, your Workshop favourites (to import Wallpaper Engine's favourites), downloads, your subscriptions, favourites and ratings, Workshop comments and their authors' public names (all through the Steam login) |
| **GitHub** | When the app checks for updates (unless turned off) | Reading the update feed (appcast, served from openwallpaperengine.app) and downloading signed updates from GitHub Releases. No personal data is sent |
| **CEF builds** (cef-builds.spotifycdn.com) | Only when you install or update the **Chromium web engine** plugin | Downloading the pinned Chromium engine |
| **Hugging Face** | Only when you install or update the **Depth Map Generation** plugin | Downloading Apple's Core ML depth model |
| The address you give | When you use **Add Video/Image URL…** | Downloading that file |

Update checks can be turned off in [Settings › Updates](Settings-General#updates); builds from source never check. Web wallpapers are web pages and **may load their own online content**; that traffic is the wallpaper's, not OWE's. **Send Android Exports over Wi-Fi** works only on your local network; the **MCP Server** plugin, the [command line](Command-Line) and [web wallpaper devtools](Web-Wallpaper-Devtools) (127.0.0.1, port 9222, off by default and only until the app quits) work only on your own Mac.

## Your Steam login

> [!IMPORTANT]
> Your Steam **password and Steam Guard code go only to Steam**, once. OWE **never stores, logs or sends them anywhere else**. It keeps only Steam's **sign-in token**, in your Keychain.

- You can avoid typing your password into OWE entirely by logging in with the Steam mobile app's QR code ([Steam login](Steam-Login)).
- SteamCMD and the Steam Web API key are no longer used (deprecated since 1.0.0-beta.13).

## Permissions

- **System Audio Recording** (Screen & System Audio Recording before macOS 14.2) is used only to capture system **audio** for audio-reactive wallpapers. OWE asks for it only when you click Grant Access.
- **Screen Recording** is asked for only when you turn on **Check for see-through windows** in [Settings › Performance](Settings-Performance). While windows cover a display, OWE takes a tiny snapshot (about 48 pixels wide) of each window over it, keeps only how see-through each part is, and discards the snapshot at once, in memory. Nothing is saved, logged or sent, and nothing else on your screen is captured (Privacy Policy 1.5).
- **Window information** (no prompt): OWE checks window positions and sizes on your Mac to pause wallpapers when windows cover a display (**Applications Cover the Display**). Nothing is stored or sent.
- **Microphone** is asked for only when you choose an **Audio recording device** (a microphone or loopback device) in Settings › Optimizations › Audio. The sound is used only to drive audio-reactive wallpapers on your Mac.
- **Media blocklist**: apps you block there are hidden from wallpapers' Now Playing.
- **Now Playing** reads the current track locally from macOS, only while **Media integration support** is on.
- File access: OWE reads the folders you choose to import or store wallpapers in. A web wallpaper can read only its own folder, the file you choose for a file property and the matching files of a folder you choose for a folder property.
- **User shortcuts** open only what you assign yourself; a wallpaper's author, its presets and Share JSON can't bind one, and a binding copied from another Mac stays blocked. A **Run Command** shortcut runs in zsh with your login environment, so assign only commands you trust.
- **Login Items**: release builds register a small background item while the Screen Saver plugin is on, so the screen saver can start the app in the background when it runs. You can turn it off in System Settings › General › Login Items. See [Screen saver](Screen-Saver).

Read more (for developers): [Workshop and Steam integration](Workshop-and-Steam-Integration)

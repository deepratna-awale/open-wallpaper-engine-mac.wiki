# SteamCMD and Steam login (deprecated)

> [!WARNING]
> **SteamCMD and the Steam Web API key are deprecated.** Since 1.0.0-beta.13 Open Wallpaper Engine uses neither. One sign-in with the Steam mobile app (or your password and Steam Guard code) replaces both, through a helper built into the app.

See **[Steam login](Steam-Login)** for how to log in now.

If you set up SteamCMD or a Web API key for an earlier beta, there is nothing to migrate:

- Delete the old SteamCMD, `~/Library/Application Support/Open Wallpaper Engine/steamcmd` (or `brew uninstall steamcmd` if you installed it with Homebrew and don't use it otherwise).
- Revoke the Web API key at [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey) if you don't use it for anything else.
- A leftover hidden `.owe-steamcmd` folder in your Wallpaper Storage folder can be deleted.

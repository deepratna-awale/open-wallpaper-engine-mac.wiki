# Steam login

Open Wallpaper Engine talks to Steam through one sign-in. Workshop browsing and search, downloads, the [Wallpaper Engine assets](Wallpaper-Engine-Assets), importing your subscriptions and favourites, and your Workshop subscriptions, favourites and ratings all use it. The account **must own Wallpaper Engine** to download it or Workshop items.

> [!NOTE]
> **SteamCMD and the Steam Web API key are deprecated.** Since 1.0.0-beta.13 the app uses neither: the Steam mobile app login replaces both, and there is nothing else to install or set up. If you set them up for an earlier beta, there is nothing to migrate. You can delete the old SteamCMD (`~/Library/Application Support/Open Wallpaper Engine/steamcmd`, or `brew uninstall steamcmd` if you installed it with Homebrew) and revoke the key at [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey).

## Logging in

Log in from the **Workshop** tab, from **Settings › Assets › Steam Login**, or in the setup assistant.

**With the Steam mobile app (recommended)**

1. Click **Log In with the Steam Mobile App**. A QR code appears.
2. In the Steam mobile app, open **Steam Guard** and scan the code.
3. Approve the login in the app. Open Wallpaper Engine shows *Logged in to Steam as …*.

**With your account name and password**

1. Click **Log in with your account name and password instead**.
2. Enter your **Steam Username** and **Password**, then click **Log In**.
3. If Steam asks, enter the **Steam Guard Code** from the Steam mobile app or the email Steam sent, or approve the login in the Steam mobile app.

Right after logging in, the app checks the account's licences and says so if *This Steam account can't download Wallpaper Engine items.*, instead of waiting for the first download to fail.

**Log Out** in Settings › Assets › Steam Login (or the Workshop tab) forgets the login.

## How long the login lasts

Steam's login lasts about **200 days** and isn't renewed. From two weeks before it ends, Settings › Assets › Steam Login and the Workshop tab show the end date with **Log In Again**. If Steam refuses the login earlier (you changed your password, or removed the device in Steam), the app signs out and asks you to log in again.

## What the login does on your Steam account

As in Wallpaper Engine:

- Downloading a Workshop item (or setting it as wallpaper, or keeping its preview) **subscribes** to it. Items the app downloads by itself because a wallpaper requires them aren't subscribed.
- **Unsubscribe** unsubscribes from items the app downloaded.
- The **heart** on a Workshop item adds it to or removes it from your **Workshop favourites**.
- **Rate Up** / **Rate Down** in a Workshop item's menu rate it; your own rating shows filled in.
- While the app is open, an item you subscribe to elsewhere (the Steam app, the website, your phone) downloads straight away. Unsubscribing elsewhere leaves the installed copy. Favourites changed elsewhere reach the hearts when the app comes forward (at most every 2 minutes) or within 30 minutes.
- At login and every 6 hours, installed Workshop items that changed on Steam are **updated**, fetching only the changed parts.

Without the login, or when Steam refuses a change, the action still happens in the app and the failure is logged.

## How it works

The app ships a small helper, `owe-steam-helper`, that talks to Steam over Steam's own client protocol (SteamKit2) and downloads with DepotDownloader's code built in. It runs inside the app; nothing is downloaded or installed. Developers: [Workshop and Steam integration](Workshop-and-Steam-Integration).

## Privacy of your login

> [!IMPORTANT]
> Your **password and Steam Guard code go only to Steam**, through the helper, once. They are **never stored or logged**. The app keeps only Steam's sign-in token (with your account name and SteamID) in the **macOS Keychain**.

- For Steam, the app contacts only Valve's Steam servers.
- See [Privacy](Privacy) for the full picture.

## Common problems

| Problem | What to try |
|---|---|
| The QR code never logs in | Make sure you scan it from **Steam Guard** in the Steam mobile app, signed in to the account you want; the code is replaced from time to time, so scan the one on screen now. Or log in with your password. |
| "That code didn't work. Try again." | Enter the newest Steam Guard code; codes change every 30 seconds. |
| "This Steam account can't download Wallpaper Engine items." | The account doesn't own Wallpaper Engine. Log out and log in with the account that does. |
| Downloads start failing after months | The login has ended: **Log In Again** in Settings › Assets › Steam Login. |
| Asked to log in again unexpectedly | Steam refused the saved login (password change, device removed). Log in again. |

More in [Troubleshooting](Troubleshooting).

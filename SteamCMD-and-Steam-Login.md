# SteamCMD and Steam login

Open Wallpaper Engine talks to Steam through **SteamCMD**, Valve's official command-line Steam client. It uses SteamCMD for Workshop downloads and for installing the [Wallpaper Engine assets](Wallpaper-Engine-Assets). This page covers how SteamCMD gets onto your Mac, how to sign in, and what happens to your login details.

## SteamCMD is installed for you

You don't need to install anything. When no working SteamCMD is found, OWE **downloads it from Valve** (over HTTPS, not bundled with the app), checks and extracts it, and lets it update itself once. This happens in the background at launch and when you open the Workshop tab or Settings › Assets.

- OWE's own copy lives in `~/Library/Application Support/Open Wallpaper Engine/steamcmd`.
- An **existing** SteamCMD is used if found: Homebrew's (`brew install steamcmd`), one inside Steam, or one you pick with **Browse…**.
- A failed automatic install waits for the next of those moments instead of retrying on its own; **Try Again** retries at once.

### Settings › Assets › SteamCMD

| Control | What it does |
|---|---|
| **Status** | **Ready** or **Missing** |
| **Location** / **Size** | Where the SteamCMD in use is, and how big OWE's own copy is |
| **Install SteamCMD automatically** | On by default. Turn off to stop background installs. |
| **Install SteamCMD** | Installs it now (shown while it's missing) |
| **Reinstall**, **Show in Finder**, **Remove** | For OWE's own copy. Remove moves it to the Trash. |

## Logging in to Steam in the app

Open the **Workshop** tab. If you aren't signed in, you see the **Steam Login** form.

1. Enter your **Steam Username** and **Password**, then click **Log In**.
2. If Steam asks for it, enter your **Steam Guard Code**.
3. Or click **Use Cached Session** to reuse a login SteamCMD already saved.

The account **must own Wallpaper Engine** to download it or Workshop items.

## Logging in via Terminal

If you prefer to type your password only into Valve's tool, click **Prefer to sign in yourself? Log in with SteamCMD in Terminal**.

1. Enter your Steam username. OWE shows the command to run (**Copy** copies it).
2. Click **Open in Terminal**, or paste the command into Terminal yourself.
3. SteamCMD asks for your password and Steam Guard code there.
4. Back in OWE, click **I've Signed In**. OWE reuses the login SteamCMD saved. If there is none, it says "SteamCMD has no saved login for this account. Finish signing in in Terminal, then try again."

## Downloads keep one SteamCMD session

After the first Workshop download, SteamCMD **stays running and logged in** between downloads, so queued downloads run back to back instead of starting SteamCMD and logging in again for each one. It quits after five idle minutes, when the login changes, before other SteamCMD work (such as installing the assets) and when the app quits. If it stops answering or loses its connection, the item gets one more try in a new SteamCMD. Previews and logging in still start SteamCMD on their own.

## Privacy of your login

> [!IMPORTANT]
> Your **password and Steam Guard code go straight to SteamCMD** and are **never stored, logged or sent anywhere else**. OWE remembers only your **account name**, to reuse SteamCMD's saved login. SteamCMD keeps its own login token on your Mac.

- The account name and the Steam Web API key are kept in the macOS Keychain.
- For Steam, OWE contacts only Valve: Steam for the Workshop and assets, and Valve's server to download SteamCMD.

See [Privacy](Privacy) for the full picture.

## Common problems

| Problem | What to try |
|---|---|
| "steamcmd Not Found" | Wait for the automatic install, click **Install SteamCMD**, run `brew install steamcmd`, or **Browse…** to an existing `steamcmd`, then **Re-detect**. |
| "SteamCMD is updating itself…" | Normal on first run; wait for it to finish. |
| Login keeps asking for Steam Guard | Use the Terminal login, then **I've Signed In**. |
| Downloads fail with "not connected" | The [storage folder](Wallpaper-Storage) is on a disconnected drive. Connect it or choose another folder. |

Read more (for developers): [Workshop and Steam integration](Workshop-and-Steam-Integration)

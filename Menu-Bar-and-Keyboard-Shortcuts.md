# Menu bar and keyboard shortcuts

Open Wallpaper Engine lives in the menu bar, so you can pause, mute or switch wallpapers without opening its window. This page lists the menu bar menu, the app menus, hotkeys and every keyboard shortcut. Scripts can control the app too; see [Command line](Command-Line).

## The menu bar menu

Click the OWE icon in the menu bar. The icon follows the menu bar's appearance (light or dark). **Settings › General › macOS › Show in Menu Bar** (on by default) hides or shows it, and **Show in Dock** (off by default) keeps the Dock icon while no window is open. With both off, the app keeps running in the background once its windows close; open it again from Applications or Spotlight.

<img src="images/menubar-menu.jpg" alt="The menu bar menu" width="350">

| Item | Shortcut | What it does |
|---|---|---|
| **Show Open Wallpaper Engine** | ⇧⌘1 | Opens the main window |
| **Show Details** | – | Opens the main window in Details Only, with the wallpaper's settings |
| **Recent Wallpapers ›** | – | The wallpapers you used recently, with their type; rebuilt each time the menu opens |
| **Set Up Assets…** | – | Shown only while the [Wallpaper Engine assets](Wallpaper-Engine-Assets) are missing; opens Settings › Assets |
| **Browse Workshop** | ⌘2 | Opens the Workshop tab |
| **Send Android Exports over Wi-Fi…** | – | Shares your Android exports on the local network, with a QR code to scan on the device |
| **Settings** | ⌘, | Opens Settings |
| **Check for Updates…** | ⌥⌘U | Checks for a new version; reads **Install Update and Relaunch** while a downloaded update waits, and installs it |
| **Support & FAQ** | – | Opens the Troubleshooting page of this wiki |
| **Mute** / **Unmute** | ⇧⌘M | Silences wallpapers |
| **Pause** / **Resume Wallpapers** | ⌥⌘P | Pauses playback |
| **Stop Wallpapers** / **Resume Wallpapers** | – | Stops the wallpapers and frees their resources |
| **Next Wallpaper** / **Previous Wallpaper** | ⌥⌘→ / ⌥⌘← | Steps through the playlist, or picks from the library when no playlist plays |
| **Take Screenshot** | – | Saves a PNG of the wallpaper alone |
| **Quit** | ⌘Q | Quits OWE |

The shortcuts are the app's menu shortcuts; the menu shows them for reference. While the video memory is full and wallpapers are paused for it, the menu says so. The **Dock menu** offers the same items without Quit.

## App menus and shortcuts

| Menu | Item | Shortcut |
|---|---|---|
| Open Wallpaper Engine | About Open Wallpaper Engine | – |
| | Check for Updates… | ⌥⌘U |
| | Settings… | ⌘, |
| | Hide / Hide Others | ⌘H / ⌥⌘H |
| | Quit | ⌘Q |
| File | Import Wallpaper from Folder… | ⌘I |
| | Send Android Exports over Wi-Fi… | – |
| | Close Window | ⌘W |
| Edit | Undo / Redo | ⌘Z / ⇧⌘Z |
| | Cut / Copy / Paste | ⌘X / ⌘C / ⌘V |
| | Select All | ⌘A |
| | Find… | ⌘F |
| View | Installed / Workshop / Downloads / Playlists | ⌘1 / ⌘2 / ⌘3 / ⌘4 |
| | Show Filter Results | ⌃⌘S |
| | Details Only | ⇧⌘D |
| | Enter Full Screen | ⌃⌘F |
| Playback | Pause or Resume Wallpapers | ⌥⌘P |
| | Stop Wallpapers | – |
| | Mute or Unmute | ⇧⌘M |
| | Next / Previous Wallpaper (in Playlist) | ⌥⌘→ / ⌥⌘← |
| Window | Minimize | ⌘M |
| | Wallpaper Explorer (main window) | ⇧⌘1 |
| | Scene Edit / Export | ⌥⌘I |
| | Wallpaper Editor | ⌥⌘E |
| Help | Open Wallpaper Engine Help (this wiki) | ⌘? |
| | Support & FAQ, Keyboard Shortcuts, Terms of Use, Privacy Policy, Report a Problem…, Report a Security Issue | – |
| Help › Debug | Reset First Launch, Toggle Desktop Wallpaper Window (Debug), Reset All Trusted Wallpapers | – |

You can change these in System Settings › Keyboard › Keyboard Shortcuts › App Shortcuts. **Help › Keyboard Shortcuts** shows them in Settings › General.

## Hotkeys

**Settings › General › Hotkeys** sets system-wide hotkeys that work in every app and need no permission (each needs ⌘, ⌥ or ⌃): pause, stop, mute, next and previous wallpaper, screenshot, start the screen saver, and opening the main window, Settings or the editor, among others. As in Wallpaper Engine, you can also give a hotkey to:

| What | Where | What the hotkey does |
|---|---|---|
| A playlist | The shortcut field in the playlist's header on the Playlists tab | Starts the playlist |
| A wallpaper | Its context menu in Installed › **Assign Hotkey…** (then **Change Hotkey…** or **Remove Hotkey**) | Sets that wallpaper on the display that was selected when you assigned it, found again by the display's identity after it reconnects |
| A display profile | The Displays sheet's **Profile › Hotkeys** | Loads the profile |

The wallpaper and profile hotkeys are listed in Settings › General › Hotkeys under **Change Wallpaper**, each with a Remove button. A shortcut that a playlist, another hotkey, a wallpaper or profile, a menu command, macOS or another app already uses asks first and names it (**Use Anyway**, **Choose Another**). A wallpaper that runs code still asks for trust the first time.

## Other keys

| Where | Key | Action |
|---|---|---|
| Installed and Workshop grids | ⌘-click / ⌃-click | Add to or remove from the selection |
| | ⇧-click | Select a range (Discover too, within a row or list) |
| | ⌘A | Select All: in Installed, every wallpaper the folder shown lists; in Workshop, the page shown; in Discover, the list opened with See More, or every row |
| | Double-click | Open the preview window |
| Installed folders | ⌘[ | Back up one folder |
| Scene Edit / Export | ⌘K | Focus the search field |
| | Arrow keys | Move the selected object 10 px (⇧ 50 px, ⌃ 1 px) |
| Sheets (Display Settings, Create Playlist, Add URL) | Return / Esc | Confirm / cancel |
| Workshop preview window | Esc | Close it and stop playback |

Read more (for developers): [UI, localization and settings storage](UI-Localization-and-Settings-Storage)

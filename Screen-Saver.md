# Screen saver

Open Wallpaper Engine installs a screen saver that shows your wallpaper **live**: while the screen saver runs, the app draws each display's wallpaper as it does on the desktop, so clocks, dates, scripts and audio-reactive parts move. Nothing is recorded.

## The Screen Saver plugin

**Settings › Plugins › Screen Saver** (on by default) installs the Open Wallpaper Engine screen saver. **Open Screen Saver Settings…** opens the System Settings pane that holds the screen savers (Screen Saver, or Wallpaper on newer macOS), where you choose it. The app never changes the system's screen saver setting itself. Turning the plugin off removes the screen saver.

## What it shows

- **Scenes** are drawn live, with the screen saver's own settings: clocks show the time, audio-reactive parts follow what the Mac plays, and the sound stays off. Scripts can tell they run in the screen saver.
- **Web wallpapers and WebM videos** are drawn by the Chromium engine, whichever engine the desktop uses, since WebKit stops a page the screen saver covers. Without the Chromium engine they show their picture, and Settings › Plugins › Screen Saver offers to install it.
- **Video wallpapers** (MP4, M4V and MOV) play live, as the desktop places them, silent and looping. A video already playing on the desktop is decoded only once. A video set as the screen saver starts on its first frame.
- Application wallpapers can't be used.

Until the first frames come, each display shows its lock-screen picture. When the screen saver shows the wallpaper a display already runs, it is live at once. The app draws only while the screen saver runs; another screen saver or System Settings' preview never makes it draw. After the screen saver stops, the lock screen keeps the last frame.

System Settings' preview shows the current picture at once and updates when you set another wallpaper, without reopening the pane.

## Screen Saver Same as Wallpaper

**Settings › General › macOS › Screen Saver Same as Wallpaper** (on by default, below Show Wallpaper on Lock Screen): on, each display's screen saver shows that display's own wallpaper.

It always says what the screen saver shows:

- Setting a wallpaper as the screen saver (from a menu, the Details panel or the Screen Saver tab) turns it off.
- Turning it on clears that wallpaper, as **Stop Using as Screen Saver** does.
- Turning it off sets the main display's wallpaper as the screen saver on every display.
- **Restore Defaults** on the General tab turns it back on. It applies at once, so the Settings window's Cancel doesn't undo it.

## Set as Screen Saver

**Set as Screen Saver** in a wallpaper's context menu (Installed, Discover and Workshop; the last two download it first) and in the Details panel (below **Set as Wallpaper**) make that wallpaper the screen saver at once, with its default settings: every layer as authored, clocks on, its own property defaults. Either turns the plugin on if it is off.

- Scenes, video wallpapers, web wallpapers and WebM videos can be set. A web wallpaper or WebM video needs the Chromium engine: without it, Set as Screen Saver offers to install it, and the Details panel shows **Install the Chromium Engine** under its disabled button.
- When the selected wallpaper is the screen saver, the Details panel's button reads **Screen Saver** with a checkmark, with **Stop Using as Screen Saver** beside it.

### The Screen Saver tab

To customise a scene for the screen saver, open [Scene Edit / Export](Scene-Inspector) and choose its **Screen Saver** tab. It runs a private copy of the wallpaper: turning layers on or off and changing user properties there never touches your desktop. The tab's **Set as Screen Saver** makes this version the screen saver, drawn live with those choices; **Stop Using as Screen Saver** goes back to the desktop's wallpapers. A video wallpaper opens on this tab too, with its video playing.

With several displays, Display Settings' **Screen saver layout** chooses how the screen saver spreads over them: the same as the wallpaper (the default), each display's own wallpaper, one stretched, or one cloned. See [Displays and playback rules](Displays-and-Playback-Rules).

## The background item

Release builds register a small background item while the Screen Saver plugin is on. It is listed as Open Wallpaper Engine in **System Settings › General › Login Items › Allow in the Background**. When a screen saver starts while the app isn't running, it launches the app in the background, with no window or Dock icon. It never launches the app when you only select the screen saver or click Preview. A copy it launched quits two minutes after the screen saver ends, unless you opened one of its windows.

If you turn it off in Login Items, Settings › Plugins › Screen Saver says so and opens Login Items. The screen saver then shows only its still picture while the app isn't running.

## Two screen savers

System Settings may list two screen savers called Open Wallpaper Engine. Both show the same live wallpaper:

- the **classic** screen saver, installed in `~/Library/Screen Savers`, which works in every build;
- a **screen saver extension** inside the app (release builds), which has its own sandbox and gets the frames from the app directly.

Pick either. If one stops working after a macOS update, the other should still work.

## The lock-screen picture

**Settings › General › Show Wallpaper on Lock Screen** (on by default) sets each display's desktop picture to a picture of what it shows, so macOS shows it on the lock screen. That picture is also the screen saver's fallback until its first live frames come. A scene's picture leaves out its text and clock hands, so it never shows a stale time. Your own picture comes back when the setting is turned off or the app quits.

## No recordings

Earlier versions recorded a loop of the wallpaper for the screen saver. The recordings, **Record**, Preview Recording and the daily re-recording are gone: everything is drawn live. When the app starts, a recording you had set as the screen saver becomes that wallpaper drawn live, and the old recordings and the video files earlier versions linked or copied into the screen saver's folder are deleted (only the app's own files, never anything in your library).

Read more (for developers): the repository's [docs/screen-saver.md](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/screen-saver.md) and [Architecture](Architecture)

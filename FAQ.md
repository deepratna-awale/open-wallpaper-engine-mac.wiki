# FAQ

Short answers to common questions. Each links to the page with the details.

## Getting started

### Do I need Wallpaper Engine?
For **scene** wallpapers and the **Steam Workshop**, yes. Scenes need WE's built-in effects, materials, shaders, fonts and SceneScript runtime, which OWE doesn't ship. **Settings › Assets** downloads them from your own copy on Steam, keeps only those files and WE's default wallpapers, and deletes the rest. Or you can choose an existing WE folder. See [Wallpaper Engine assets](Wallpaper-Engine-Assets).

### Do I need to own Wallpaper Engine?
For scenes and the Workshop, yes: Steam lets the app download Wallpaper Engine and Workshop items only for an account that owns it. **Video and web wallpapers** you already have can be imported and played without Steam.

### Do I need Wallpaper Engine's assets for the editor?
Yes, for most of it. The Wallpaper Editor's canvas draws scenes, which need the assets. Its effect and preset catalogue, **Add Effect › New** (WE's blank effect), the Shader Editor's **Replace Shader**, the script editor's **Snippets** and **New Wallpaper… › From a Template** all read files from your Wallpaper Engine copy, which the assets copy keeps. The Empty scene template needs none, and where WE has no snippet the editor uses its own. See [Wallpaper Engine assets](Wallpaper-Engine-Assets#what-the-wallpaper-editor-uses) and [Wallpaper Editor](Wallpaper-Editor).

### What does "Wallpaper Engine format" mean?
Wallpapers made for Wallpaper Engine are folders with a `project.json` and their content: a `scene.json` or `scene.pkg` with textures, materials and shaders, a video file, or an HTML page. OWE reads those files directly, so Workshop items and wallpapers you made yourself both work.

### Do I need to install SteamCMD, a Steam Web API key, Homebrew or shader tools?
No. SteamCMD and the Steam Web API key are deprecated and no longer used (since 1.0.0-beta.13): you sign in once with the Steam mobile app (or your password), and a helper built into the app talks to Steam. Shaders are translated with a compiler built into the app. See [Steam login](Steam-Login).

## Wallpapers

### Which wallpapers don't work?
**Application** wallpapers are not supported. Scene support is broad but still growing; a wallpaper that stalls or crashes the app is skipped on the next launch and marked in the library. See [Scene wallpapers](Scene-Wallpapers).

### Where are wallpapers stored?
In `~/Documents/Open Wallpaper Engine` by default. You can choose another folder in Settings › Assets and move the library there. Every Workshop download lands in that folder. See [Wallpaper storage](Wallpaper-Storage).

### Can I sort my wallpapers into folders?
Yes. The Installed tab has folders, as Wallpaper Engine does, and can import Wallpaper Engine's own. See [Library and Installed](Library-and-Installed#folders).

### Can I use a different wallpaper on each display?
Yes. Use **Displays** in the main window. Right-click a display for **Copy to** and **Swap with**. See [Displays and playback rules](Displays-and-Playback-Rules).

### Can I play a wallpaper in a window?
Yes. Right-click it in Installed › **Play in Window**. See [Play in Window](Play-in-Window).

### Can I change how a wallpaper looks without editing it?
Yes. **Details › User Scene Settings** has the User Adjustments: hue, saturation, Color Pop (keep one colour, picked with the eyedropper), dim, bloom, blur, Wallpaper Engine's Tint, Local Contrast, Chromatic Aberration, VHS and Film Grain, animation speed and pause. Each slider can follow the music. They draw over the wallpaper and never change its files. **Details Only** (⇧⌘D) narrows the window to the settings so you can watch the wallpaper while you change them. See [Library and Installed](Library-and-Installed#the-details-panel).

### Can I make a wallpaper from a picture?
Yes. **Add Wallpaper (+) › New Wallpaper… › From a Picture** makes a scene the picture fills, and can resize the picture to a display size first. It then opens in the Wallpaper Editor. See [Importing wallpapers](Importing-Wallpapers#new-wallpaper).

### Can I make my own wallpapers?
Yes. Any valid Wallpaper Engine project works: make it in Wallpaper Engine's editor on Windows, or write the files by hand, and import the folder. OWE's own [Wallpaper Editor](Wallpaper-Editor) (**Edit Wallpaper** under the library grid) edits scene wallpapers on your Mac, including effect shaders in its [Shader Editor](Shader-Editor): **File › Save** keeps your changes beside the wallpaper, and **Save as New Wallpaper…** adds your version to the library as a normal Wallpaper Engine wallpaper.

### Can I import 3D models?
Yes, **FBX** and **OBJ** files, in the Wallpaper Editor (**Add Layer › Model…**, then **Import FBX or OBJ…**, or drop the file on the canvas). Collada, glTF, `.blend`, `.3ds` and `.lxo` files are not read. See [Model import](Model-Import).

### Does OWE show HDR?
Yes, on a display with EDR (extended dynamic range) headroom. Set **Settings › Performance › Post-Processing** to **Ultra (Display HDR)**, which appears only when a display can show HDR. Scenes then output EDR, and HDR videos play in HDR on the Metal video path (the AVKit path shows them as EDR already). See [Settings › Performance](Settings-Performance#hdr-and-edr) and [Video wallpapers](Video-Wallpapers#hdr-videos).

### Is a user shortcut safe?
A user shortcut opens only what **you** assign to it in Details: a file, a folder, a website or a command. The author's value, presets and Share JSON never bind one, and a binding copied from another Mac stays blocked until you assign it again. **Run Command** runs the command in zsh with your login environment, so assign only commands you trust. See [Library and Installed](Library-and-Installed#the-details-panel).

### How do I debug a web wallpaper?
Turn on **Settings › Optimizations › Developer Tools › Web wallpaper devtools** (it lasts until the app quits). WebKit pages can then be inspected from Safari's Develop menu, and Chromium pages with Chromium's DevTools on 127.0.0.1, port 9222; **Open Devtools** takes you there. See [Web wallpaper devtools](Web-Wallpaper-Devtools).

## Screen saver

### Is the screen saver live? Does the app need to be running?
It is live: while the screen saver runs, OWE draws each display's wallpaper as it does on the desktop, so clocks, scripts and audio-reactive parts move. Nothing is recorded. When the app isn't running, the screen saver launches it in the background, with no window or Dock icon, through a background item (System Settings › General › Login Items). Web and WebM wallpapers move there only with the Chromium engine. See [Screen saver](Screen-Saver).

## Performance and power

### Why is a wallpaper's first load slow?
Its shaders are translated to Metal the first time, then cached on disk. Later loads are fast.

### Will it drain my battery? How do I save battery?
You decide. **On battery: use a lower quality preset** in Settings › Performance draws wallpapers with a lower preset (and an optional 15, 20 or 30 FPS cap) on battery or in Low Power Mode, and puts your own settings back on power. The **Laptop on battery** rule (on Macs with a battery) can pause or stop wallpapers instead. You can also lower the FPS, keep Render Resolution at Your Display, or move the Quality ↔ Efficiency slider toward Efficiency. See [Battery and power](Battery-and-Power).

### How do I free disk space?
**Settings › Performance › Caches › Clear Caches…** deletes the caches except what the wallpapers on screen use; caches unused for 60 days are also deleted on their own. **Settings › Optimizations › Converted Wallpapers** can remove original packages. See [Wallpaper storage](Wallpaper-Storage#caches-and-disk-space).

## The app

### Can I control OWE from scripts or the command line?
Yes. The app's executable takes Wallpaper Engine's `-control` commands (pause, play, mute, open a wallpaper, next wallpaper, playlists, profiles, properties and more) and hands them to the running app, in WE's spelling or as `--control open-wallpaper …`. MCP clients can use the MCP Server plugin. See [Command line](Command-Line).

### Can I hide the Dock icon?
The Dock icon shows only while a window is open, unless you turn on **Show in Dock** in Settings › General › macOS. **Show in Menu Bar** hides or shows the menu bar icon. With both off, the app keeps running in the background once its windows close; open it again from Applications or Spotlight. See [Settings › General](Settings-General#macos).

### Why does the app ask for the Microphone?
Only when you choose an **Audio recording device** (a microphone or a loopback device such as BlackHole) in Settings › Optimizations › Audio, so audio-reactive wallpapers can hear that input. With the Default device, it uses the System Audio Recording permission instead. See [Settings › Optimizations](Settings-General#audio).

### Why does Now Playing need macOS 15.4?
From macOS 15.4, OWE reads the live media session through a small script run by the system's `/usr/bin/perl`; earlier versions use an older system interface. Turn on **Media integration support** in Settings › Optimizations.

### Is my Steam login safe?
Your password and Steam Guard code go only to Steam, once, and are never stored or logged. Logging in with the Steam mobile app's QR code avoids typing a password at all. The app keeps only Steam's sign-in token, in the macOS Keychain. See [Steam login](Steam-Login).

### What data does the app keep or send?
Everything stays on your Mac. There is no server and no analytics. OWE contacts Valve (Steam), GitHub, to check for and download app updates without sending personal data, and an optional plugin's publisher only when you install that plugin; update checks can be turned off in Settings › Updates. Web wallpapers may load their own online content. See [Privacy](Privacy).

### Is OWE affiliated with Wallpaper Engine?
No. See [Legal and credits](Legal-and-Credits).

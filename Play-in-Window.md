# Play in Window

**Play in Window**, as in Wallpaper Engine, plays a wallpaper in an ordinary, resizable window beside the desktop. Use it to preview a wallpaper at another size or shape without changing your desktop.

<a href="https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/media/demo/play-in-window.webm"><img src="images/demo-play-in-window.webp" alt="A scene playing in a window (demo clip)" width="720"></a>

## Opening a window

Right-click a wallpaper and choose **Play in Window**:

| Item | Window size |
|---|---|
| **Full HD Preview** | 1920 × 1080 pixels |
| **Phone Preview** | 607 × 1080 pixels, Wallpaper Engine's phone shape |
| **Maximized Preview** | The whole visible screen |

A window larger than the screen keeps its shape and shrinks to fit.

## How it behaves

- Every wallpaper type the app plays works in a window, on a renderer of its own, at the desktop's volume and speed.
- The window takes the mouse and keyboard: a scene sees the cursor and clicks over it, and a web page gets them directly.
- The window can go full screen.
- Choosing Play in Window for another wallpaper shows it in the same window, as Wallpaper Engine reuses its "Wallpaper Pop-out" window.
- A web wallpaper plays in a window once you have trusted it as a wallpaper.

## From the command line

The [command line](Command-Line) opens windows too, with more control:

```sh
OWE="/Applications/Open Wallpaper Engine.app/Contents/MacOS/Open Wallpaper Engine"
"$OWE" -control openWallpaper -file "$HOME/Wallpapers/Forest" -playInWindow "Phone" -width 607 -height 1080 -activate
"$OWE" -control closeWallpaper -location "Phone"
```

- `-playInWindow <name>` opens the wallpaper in a window of that name, or shows it in the open window of that name. The context menu's window is named "Wallpaper Pop-out".
- `-width` and `-height` set the size in pixels (default 1920 × 1080).
- `-x` and `-y` place its top-left corner, in pixels from the main display's top-left corner (default: centred).
- `-borderless` leaves out the title bar and border; drag the window by the wallpaper.
- `-activate` brings the window and the app to the front.
- `-control closeWallpaper -location <name>` closes the window.

See also: [Library and Installed](Library-and-Installed) and [Displays and playback rules](Displays-and-Playback-Rules)

# Video wallpapers

**Video** wallpapers play a looping video file. Open Wallpaper Engine plays them without Wallpaper Engine's assets and without Steam.

## Formats

| Format | How it plays | Notes |
|---|---|---|
| **MP4, MOV, M4V** (H.264, HEVC) | AVFoundation (Apple AVKit) | Full feature set |
| **WebM** (VP8/VP9) | WebKit's built-in `<video>` player (Chromium's when the Chromium web engine plugin is installed), used only when AVFoundation can't play the file | See the limits below |

## Controls

In **Details › Properties** for a video:

| Control | What it does |
|---|---|
| **Placement** | Fill, Fit, Center, Stretch or Zoom |
| **Volume** | The video's own volume |
| **Video Speed** / **Audio Speed** | Playback rates, with a toggle to link them |

Videos open in [Scene Edit / Export](Scene-Inspector) too, on its **Screen Saver** (the video itself, drawn live), **iPhone & iPad Export** (a Live Photo from the video's frames) and **Android Export** (the file packed as Wallpaper Engine packs it) tabs.

In the [screen saver](Screen-Saver), a video wallpaper plays live, silent and looping, as the desktop places it. When the desktop already plays it on that display, the screen saver draws from that player, so the video is decoded once. [Play in Window](Play-in-Window) plays a video in a window of its own.

The menu bar's **Mute** and **Pause** apply to videos too, and so do the [playback rules](Displays-and-Playback-Rules), per display. A video shown on several displays uses one player and plays its sound once.

## Music sync

Video wallpapers can move with the music: **Sync Video to Music** in Details (User Scene Settings) drives **zoom**, **pace**, **tilt** and **saturation** from the sound your Mac plays. It needs the [System Audio Recording permission](Settings-Plugins-Permissions-Diagnostics-About) (Screen & System Audio Recording before macOS 14.2). A video with its own soundtrack follows that; when it is silent, it follows whatever else is playing.

## User Adjustments

With the Metal video framework ([Settings › Optimizations › Video › Video Framework](#video-framework-experimental)), a video is drawn by the scene renderer and gets the same **User Adjustments** as a scene in Details › User Scene Settings: hue, saturation, Color Pop, dim, bloom, blur, Wallpaper Engine's Tint, Local Contrast, Chromatic Aberration, VHS and Film Grain, each slider able to follow the music. See [Library and Installed](Library-and-Installed#the-details-panel).

## WebM limits

WebM plays through WebKit, confined to the wallpaper's folder (no network). **Placement, looping, volume, speed, per-display pause and music sync** work.

## HDR videos

HDR videos (PQ / HDR10 or HLG) show in HDR on a display with EDR headroom:

- With the **Metal** video framework, set **Settings › Performance › Post-Processing** to **Ultra (Display HDR)**. Highlights above SDR white show above it, clamped as Wallpaper Engine clamps them. SDR videos, and every video under the other settings, play as before, at the same cost.
- With **Apple AVKit**, HDR videos already show as EDR.

## Video loading

**Settings › Optimizations › Video › Video loading** is Wallpaper Engine's video read mode:

| Option | What it does |
|---|---|
| **From disk** (default) | Reads the video file again on every loop, as before |
| **In memory** | Reads the file once and plays it from memory, so the disk can rest (useful for a hard disk or a network volume), for about the file's size in memory |

It applies to both video frameworks, from the next time a video opens.

## Video Framework (experimental)

**Settings › Optimizations › Video › Video Framework** chooses how videos are drawn:

| Option | What it does |
|---|---|
| **Apple AVKit** | Plays the video in a standard player view |
| **Metal (effects apply to video)** (default on a Mac with Metal) | Draws the video through the scene renderer, the way Wallpaper Engine does, so effects and music sync apply to it. It needs the [Wallpaper Engine assets](Wallpaper-Engine-Assets); without them videos play through AVKit. **Experimental.** |

## Adding videos

Use **+ › Add Video Wallpaper…**, drag a file onto the Installed grid, or add a link with **+ › Add Video/Image URL…**. See [Importing wallpapers](Importing-Wallpapers).

Read more (for developers): [Video and web internals](Video-and-Web-Internals)

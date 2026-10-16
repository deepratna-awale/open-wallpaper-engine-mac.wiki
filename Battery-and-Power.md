# Battery and power

Wallpapers draw all the time, so on a laptop they cost battery. Open Wallpaper Engine has Wallpaper Engine's battery rule, a lower quality preset for battery, and other settings that save power on any Mac.

## Laptop on battery

**Settings › Performance › Playback › Laptop on battery** is Wallpaper Engine's rule for what wallpapers do while the Mac runs on battery:

| Choice | What it does |
|---|---|
| **Keep Running** (default) | Wallpapers play as usual |
| **Pause** | Wallpapers stop moving and keep their last frame |
| **Stop (free memory)** | Wallpapers are unloaded to free their memory; the desktop shows your desktop picture |

Pause or Stop saves the most battery. As in Wallpaper Engine, which lists the rule only on laptops, it is listed only on Macs with a battery.

## On battery: use a lower quality preset

**Settings › Performance › Playback › On battery: use a lower quality preset** (off by default) keeps wallpapers playing, but cheaper. While the Mac runs on battery **or in Low Power Mode**, wallpapers draw with:

| Setting | Choices | Default |
|---|---|---|
| **Battery preset** | Keep My Settings, Low, Medium, High | Medium |
| **Battery frame rate cap** | None, 15 FPS, 20 FPS, 30 FPS | None |

- **It only lowers.** A setting you already have lower stays as you set it. **Keep My Settings** changes only the frame rate.
- **Nothing is saved.** It is laid over your settings: the Preset control still shows your choice, and your own settings come back on power.
- It switches live, without reloading the wallpaper, and the row says "In use now" while it applies.
- The Wallpaper Editor keeps drawing at your own settings.

On a 4K display, against Ultra at 60 fps, the battery Medium preset at 30 fps cut the GPU time per second by about 70 % on a bloom scene and 57 % on a scene of 37 particle layers. From the default Medium settings, the Low preset cut it by about 66 %.

The presets themselves are described in [Settings › Performance](Settings-Performance#presets).

## Locked screen and user switching

Wallpapers pause while the screen is locked or another user is switched in, and play again when you unlock or switch back, as Wallpaper Engine does. This works with the Playback rules (a stricter rule such as Stop still wins) and with your own Pause.

## Stopping wallpapers by hand

- **Pause** in the menu bar menu stops wallpapers moving.
- **Stop Wallpapers** (in the menu bar menu, the Playback menu, or as a hotkey) unloads every wallpaper to free its CPU, GPU and memory. The desktop shows your desktop picture until you choose **Resume Wallpapers**.

See [Menu bar and shortcuts](Menu-Bar-and-Keyboard-Shortcuts).

## Other power tips

| To save power | Change |
|---|---|
| Fewer frames | Lower **FPS** in Settings › Performance (30 or less). Scenes and web wallpapers draw no more than that. |
| Fewer pixels | Keep **Render Resolution** at **Your Display**, or turn on **Upscaling** with a lower Render Scale |
| Lighter effects | Texture Resolution › **High Performance** loads textures at half size, and draws web wallpapers at half resolution too |
| Less disk work for videos | Settings › Optimizations › Video › **Video loading** › **In memory** (below) |
| Busy with other apps | The other [playback rules](Displays-and-Playback-Rules): pause or stop when another app is fullscreen, maximized or playing audio |

### Video loading: In memory

**Settings › Optimizations › Video › Video loading** is Wallpaper Engine's video read mode:

- **From disk** (default): macOS reads a looping video past its file cache, so the whole file is read from the disk again on every loop. A 137 MB 4K video with a 27.6 s loop read 143 MB per loop, about 5 MB/s for as long as it played.
- **In memory**: the file is read once and played from memory, so nothing more is read from the disk. A hard disk can sleep, and a network volume stays quiet. It costs about the file's size in memory (215 MB against 18 MB for that video).

It applies to video wallpapers from the next time a video opens.

See also: [Settings › Performance](Settings-Performance) and [Displays and playback rules](Displays-and-Playback-Rules)

Read more (for developers): [Performance notes](Performance-Notes)

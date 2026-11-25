# Settings › Performance

The Performance tab has three sections: **Playback**, the rules that pause or mute wallpapers when you are busy or on battery, **Quality**, which trades image quality for speed, and **Caches**. The quality settings are designed for scene wallpapers; FPS applies to web wallpapers too.

<img src="images/settings-performance.jpg" alt="The Performance tab" width="540">

## Playback

These rules are explained in full in [Displays and playback rules](Displays-and-Playback-Rules).

| Setting | Options | Default |
|---|---|---|
| Other Application Focused | Keep Running, Mute, Pause (or Pause per Display / Pause All with several displays) | Keep Running |
| Other Application Maximized | Keep Running, Mute, Pause…, Stop (free memory) | Keep Running |
| Other Application Fullscreen | Keep Running, Mute, Pause…, Stop (free memory) | Keep Running |
| Applications Cover the Display | Keep Running, Pause | Pause |
| Check for see-through windows (while the above is on Pause) | On/Off; turning it on asks for Screen Recording once | Off |
| Other Application Playing Audio | Keep Running, Mute, Pause | Keep Running |
| Display asleep | Keep Running, Pause, Stop (free memory) | Keep Running |
| Laptop on battery (Macs with a battery) | Keep Running, Pause, Stop (free memory) | Keep Running |
| On battery: use a lower quality preset | On/Off | Off |
| Battery preset (while it is on) | Keep My Settings, Low, Medium, High | Medium |
| Battery frame rate cap (while it is on) | None, 15 FPS, 20 FPS, 30 FPS | None |
| Application Rules | **Edit** opens rules for specific apps (see [Displays and playback rules](Displays-and-Playback-Rules)) | None |

**On battery: use a lower quality preset** draws wallpapers with the battery preset and frame rate cap while the Mac runs on battery or in Low Power Mode ("In use now" shows under it then). It only lowers: a setting you have lower stays as you set it. Nothing is saved, the Preset control still shows your own choice, and your settings come back on power, without reloading the wallpaper. **Keep My Settings** changes only the frame rate. The Wallpaper Editor keeps drawing at your own settings. See [Battery and power](Battery-and-Power).

## Quality

### Presets

The **Preset** control (**Low**, **Medium**, **High**, **Ultra**, **Custom**) sets several options at once, including FPS and the Quality ↔ Efficiency slider. It shows the preset your settings match, or **Custom** when you have changed an option so that they match none.

| Preset | Anti-aliasing | Post-Processing | Texture Resolution | Shadows and Volumetrics | FPS | Reflections | Particle Budget | Upscaling |
|---|---|---|---|---|---|---|---|---|
| **Low** | None | Disabled | High Quality | Low | 15 | Off | Low | Off |
| **Medium** | None | Enabled | High Quality | Medium | 30 | On | Medium | Off |
| **High** | MSAA x2 | Enabled | High Quality | High | 60 | On | High | Off |
| **Ultra** | MSAA x2 | Ultra | High Quality | Ultra | 240 (no limit) | On | Unlimited | Off |

Every preset also sets Render Resolution to **Your Display** and turns Upscaling off.

### Options

| Option | Choices | Default | What it does |
|---|---|---|---|
| **Anti-aliasing** | None, MSAA x2, MSAA x4, MSAA x8 | None | Smooths jagged edges. A red warning at ×8: "only recommended for powerful high-end desktop graphics cards." |
| **Post-Processing** | Disabled, Enabled, Ultra, Ultra (Display HDR) | Enabled | Bloom and other post effects. **Ultra** adds HDR bloom to supported wallpapers (yellow warning). **Ultra (Display HDR)** appears only when a display has HDR (EDR) headroom, and outputs EDR on it; on a display without headroom it draws as Ultra. |
| **Texture Resolution** | High Quality, High Performance, Automatic | Automatic | Wallpaper Engine's setting. High Performance loads textures at half size, runs effects at half size too, and draws web wallpapers at half resolution. Automatic does so for a scene with more than 3.9 times the display's pixels (a 4K scene on a 1080p display), and for a 3D scene on a display smaller than 1080p. |
| **Effect Detail** | Match Display, Full (Wallpaper Engine) | Match Display | Sets only the size each layer's effects run at. Match Display runs them at no more than the size the layer appears on screen. Full runs them at the layer's full texture size, as Wallpaper Engine does. Render Resolution sets the size of the scene itself. |
| **Render Resolution** | Your Display, 4K, Full (each with its size) | Your Display | Your Display draws at your display's own pixels, whatever size the wallpaper was made at. 4K draws at 4K at your display's shape (3840×2160 at 16:9) and fits that to the display: text, particles and effects get sharper on a smaller display, for more GPU work. Full draws at the wallpaper's own size and places it on the display, as Wallpaper Engine does. |
| **Upscaling** | On/Off | Off | Draws the scene at the **Render Scale** (75, 67 or 50 % of each side, shown while upscaling; default 75 %) and scales it up smoothly: fewer pixels to draw, a softer picture. |
| **Shadows** | Disabled, Low, Medium, High, Ultra | Medium | Shadows cast by wallpapers' lights. Higher qualities draw larger shadow maps. |
| **Volumetrics** | Disabled, Low, Medium, High, Ultra | Medium | Light shafts from wallpapers' volumetric lights. Higher qualities march more samples at a finer resolution; Low and Medium blur a coarser buffer. |
| **FPS** | 10–240 (slider and field; 240 means no limit) | 30 | The frame rate cap for scene and web wallpapers. Yellow warning above 30, red above 60 ("High FPS may slow down your Mac!"). |
| **Quality ↔ Efficiency** | A five-stop slider | The fourth stop | Toward Efficiency, scenes cap smooth motion at 60 and then 30 fps, redraw slow changes less often, and draw blurs and glows at half or quarter size. A scene that isn't changing isn't redrawn, and a hot Mac or Low Power Mode moves further toward Efficiency. |
| **Particle Budget** | Low (10,000), Medium (25,000), High (50,000), Unlimited | Medium | The most particles one wallpaper may hold. A wallpaper made with more draws every particle system thinner, keeping its look. |
| **Reflections** | On/Off | On | Lets scenes draw their reflection effects, such as water or glass |

More options that trade quality for speed (Optimise textures, Cheaper shadows and others) are on the **Optimizations** tab; see [General, Optimizations, Updates and Privacy](Settings-General#optimizations).

## HDR and EDR

- **Ultra** renders HDR scenes with Wallpaper Engine's HDR bloom chain.
- **Ultra (Display HDR)** additionally sends extended dynamic range (EDR) to displays that can show it, for brighter highlights.
- If no connected display has HDR headroom, a saved "Ultra (Display HDR)" is shown and used as **Ultra**.
- With the Metal video framework, **Ultra (Display HDR)** also plays HDR videos in HDR. See [Video wallpapers](Video-Wallpapers#hdr-videos).

## Caches

| Item | What it does |
|---|---|
| **Cache Size** | The space Open Wallpaper Engine's caches take: optimised textures, loading pictures, editor previews, video copies, translated shaders and the GPU shader cache macOS keeps for the app |
| **Clear Caches…** | Deletes the caches now, except what the wallpapers on screen use. Wallpapers load slower once while their caches are made again; the GPU shader cache is cleared the next time the app starts. |

Entries unused for 60 days are deleted automatically. See [Wallpaper storage](Wallpaper-Storage#caches-and-disk-space).

## Performance tips

| To gain speed | Change |
|---|---|
| The biggest win on large displays | Keep Render Resolution at **Your Display**, or turn on **Upscaling** with a lower Render Scale |
| Heavy effects on big layers | Keep Effect Detail at **Match Display**; try Texture Resolution › **High Performance** |
| Fans and battery | Lower **FPS** (30 or less), turn on **On battery: use a lower quality preset**, and use the battery and fullscreen [playback rules](Displays-and-Playback-Rules). See [Battery and power](Battery-and-Power). |
| Huge particle counts | A lower **Particle Budget** |
| Volumetric light shafts | **Volumetrics** › Low or Disabled |

See also [Troubleshooting](Troubleshooting).

Read more (for developers): [Performance notes](Performance-Notes) and [Scene pipeline](Scene-Pipeline)

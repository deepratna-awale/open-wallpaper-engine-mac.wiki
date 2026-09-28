# Settings › Performance

The Performance tab has two sections: **Playback**, the rules that pause or mute wallpapers when you are busy, and **Quality**, which trades image quality for speed. The quality settings are designed for scene wallpapers and may not work as expected for other types.

![The Performance tab](images/settings-performance.jpg)

## Playback

These rules are explained in full in [Displays and playback rules](Displays-and-Playback-Rules).

| Setting | Options | Default |
|---|---|---|
| Other Application Focused | Keep Running, Mute, Pause (or Pause per Display / Pause All with several displays) | Keep Running |
| Other Application Maximized | Keep Running, Mute, Pause…, Stop (free memory) | Keep Running |
| Other Application Fullscreen | Keep Running, Mute, Pause…, Stop (free memory) | Keep Running |
| Other Application Playing Audio | Keep Running, Mute, Pause | Keep Running |
| Display asleep | Keep Running, Pause, Stop (free memory) | Keep Running |
| Laptop on battery | Keep Running, Pause, Stop (free memory) | Keep Running |
| Application Rules | **Edit** is not available yet | – |

## Quality

### Presets

The **Preset** buttons set several options at once. None of them stays selected; you can adjust each option afterwards.

| Preset | Anti-aliasing | Post-Processing | Texture Resolution | FPS | Reflections | Particle Budget |
|---|---|---|---|---|---|---|
| **Low** | None | Disabled | High Quality | 10 | Off | Low |
| **Medium** | None | Enabled | High Quality | 15 | On | Medium |
| **High** | MSAA x2 | Enabled | High Quality | 25 | On | High |
| **Ultra** | MSAA x2 | Ultra | High Quality | 30 | On | Unlimited |

### Options

| Option | Choices | Default | What it does |
|---|---|---|---|
| **Anti-aliasing** | None, MSAA x2, MSAA x4, MSAA x8 | None | Smooths jagged edges. A red warning at ×8: "only recommended for powerful high-end desktop graphics cards." |
| **Post-Processing** | Disabled, Enabled, Ultra, Ultra (Display HDR) | Enabled | Bloom and other post effects. **Ultra** adds HDR bloom to supported wallpapers (yellow warning). **Ultra (Display HDR)** appears only when a display has HDR (EDR) headroom, and outputs EDR on it; on a display without headroom it draws as Ultra. |
| **Texture Resolution** | High Quality, High Performance, Automatic | Automatic | Wallpaper Engine's setting. High Performance loads textures at half size and runs effects at half size too. Automatic does so for a scene with more than 3.9 times the display's pixels (a 4K scene on a 1080p display), and for a 3D scene on a display smaller than 1080p. |
| **Scene Detail** | Match Display, Full (Wallpaper Engine) | Match Display | Match Display draws no more detail than the display shows: a scene larger than the display is drawn at the display's size, and each layer's effects at the size it appears on screen. Full draws every effect at its texture's full size, as Wallpaper Engine does. |
| **Render Resolution** | Native, Desktop (1 pixel per point) | Native | Native draws at the display's full pixel count. Desktop draws one pixel per point (half the width and height on a Retina display) and scales up, for a quarter of the work. |
| **Volumetrics** | Disabled, Low, Medium, High, Ultra | Medium | Light shafts from wallpapers' volumetric lights. Higher qualities march more samples at a finer resolution; Low and Medium blur a coarser buffer. |
| **FPS** | 10–120 (slider and field) | 30 | The frame rate cap. Yellow warning above 30, red above 60 ("High FPS may slow down your Mac!"). |
| **Particle Budget** | Low (10,000), Medium (25,000), High (50,000), Unlimited | Medium | The most particles one wallpaper may hold. A wallpaper made with more draws every particle system thinner, keeping its look. |
| **Reflections** | On/Off | On | Planar reflections and reflective layers |

> [!NOTE]
> **Shadows.** OWE stores Wallpaper Engine's shadow quality setting (Disabled, Low, Medium, High, Ultra) and the renderer uses it, but the Performance page has **no control for it yet**; it stays at **Medium**, Wallpaper Engine's default. The presets don't change it.

## HDR and EDR

- **Ultra** renders HDR scenes with Wallpaper Engine's HDR bloom chain.
- **Ultra (Display HDR)** additionally sends extended dynamic range (EDR) to displays that can show it, for brighter highlights.
- If no connected display has HDR headroom, a saved "Ultra (Display HDR)" is shown and used as **Ultra**.

## Performance tips

| To gain speed | Change |
|---|---|
| The biggest win on Retina displays | Render Resolution › **Desktop** |
| Heavy effects on big layers | Keep Scene Detail at **Match Display**; try Texture Resolution › **High Performance** |
| Fans and battery | Lower **FPS** (30 or less) and use the battery and fullscreen [playback rules](Displays-and-Playback-Rules) |
| Huge particle counts | A lower **Particle Budget** |
| Volumetric light shafts | **Volumetrics** › Low or Disabled |

See also [Troubleshooting](Troubleshooting).

Read more (for developers): [Performance notes](Performance-Notes) and [Scene pipeline](Scene-Pipeline)

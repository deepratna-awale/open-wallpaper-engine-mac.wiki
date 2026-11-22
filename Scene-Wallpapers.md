# Scene wallpapers

**Scene** wallpapers are Wallpaper Engine's native format and the most common type on the Workshop: layered artwork with effects, particles, text, timelines, scripts, 3D models, lights and sound. Open Wallpaper Engine renders them natively with **Metal**, through each wallpaper's **own shaders** translated to Metal.

> [!IMPORTANT]
> Scenes need the [Wallpaper Engine assets](Wallpaper-Engine-Assets) from your Steam copy. Without them, a scene says it needs them.

<img src="images/live-dance-club.jpg" alt="Dance Club, an audio-reactive scene" width="720">

<a href="https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/media/demo/wallpapers-in-motion.webm"><img src="images/demo-wallpapers-in-motion.webp" alt="Scene wallpapers running live (demo clip)" width="720"></a>

## What works

### Layers and effects
- Image, composition, fullscreen and solid layers, layers that sample other layers, and **all 33 blend modes**.
- **Wallpaper Engine's own effects and materials**, including effects Workshop authors made themselves, with effect masks.
- Colour lookup tables, Wallpaper Engine's colour correction, and the image filter and colour options in a wallpaper's properties.
- Bloom, and **HDR bloom** with "Ultra" post-processing; "Ultra (Display HDR)" outputs EDR on displays that can show it.
- **Texture variants** (Wallpaper Engine 2.6): textures whose Replace and Alpha-blended options a checkbox or combo property swaps in.
- Scenes that don't clear their frame (`clearenabled` off) draw over the last frame, leaving trails, as in Wallpaper Engine.

### Text
- Text and clock layers sized, aligned and positioned as in Wallpaper Engine, with outline, blur and drop-shadow font effects, letter spacing, a background box, and effects on text layers. Scripts can change the font, anchor, padding, width and rows.
- Text is rasterised at the display's pixel density, so it stays sharp on Retina displays.

### Particles
- Every particle system is **simulated on the GPU**, in 3D, with 3D control points.
- Child systems (including ones triggered by their parent's particles), emitter bursts, delays, periodic emission, emitting from a layer's image.
- Turbulence, attractors, vortex and boid motion, ropes and trails, collision (including with a model's bones), audio response, rotation about every axis.
- Particle settings bound to user properties.
- The [Particle Budget](Settings-Performance) can thin very heavy systems.

### Animation
- **Timelines**: keyframe and texture (sprite sheet) animations follow Wallpaper Engine's single, loop and mirror rules.
- **Puppet Warp** images posed by their animations, with bone physics (springs, gravity, limits) and objects attached to bones.
- Camera shake and cursor parallax, from Wallpaper Engine's own formulas.

### 3D and lighting
- **3D models** with skinning, animation layers, morph targets and root motion, every pass of their materials, fur, and cursor events on models.
- Perspective scene cameras with camera paths, fades and shake; 2D layers sit in depth.
- **Scene lights** with light cookies, **shadows**, **planar reflections**, distance and height **fog**, and **volumetric lights**.

<img src="images/live-solar-system.jpg" alt="Solar System, a 3D scene with a live clock" width="720">

### SceneScript
- A complete **SceneScript** runtime: modules, the scene/layer/effect/material object model, animation events, `localStorage`, and cursor hit testing. Each wallpaper's scripts run on their own thread.
- Scripts can create layers, particle systems and sounds, move the fog, drive bloom, and pose puppets and models.

### Audio and media
- **Audio-reactive** layers, effects, particles and scripts, from a spectrum computed the way Wallpaper Engine computes it, in stereo. Needs the [System Audio Recording permission](Settings-Plugins-Permissions-Diagnostics-About) (Screen & System Audio Recording before macOS 14.2).
- **Sound layers** play on the scene's clock, with spatial sound placed as in Wallpaper Engine. **Scene Music** in Details turns a scene's own music on or off and sets its volume.
- **Now Playing**: scenes receive the current track (title, artist, album art) and playback state on **macOS 15.4 or later**, when **Media integration support** is on in [Settings › Optimizations](Settings-General#optimizations).

### Properties
- The author's properties show in Details: sliders, checkboxes, lists, text, colours, and file/folder pickers, honouring their conditions (including ones written as JavaScript), text rows and slider formats, in the author's translations where they have them.
- **Texture** properties: a picture or video you pick replaces a layer's image. **User shortcuts**: a clickable element opens what you assign. See [Library and Installed](Library-and-Installed#the-details-panel).
- Any property can **Sync to Music**, pulsing with the audio by an amount you choose.
- Properties are kept per display unless you [sync them](Displays-and-Playback-Rules). **Reset** returns them to the author's defaults.

## Tuning a scene

- **Placement** in Details: Fill, Fit, Center, Stretch or Zoom.
- **User Scene Settings** in Details: the User Adjustments (Hue, Saturation, Color Pop, Dim, Bloom, Blur, Wallpaper Engine's Tint, Local Contrast, Chromatic Aberration, VHS and Film Grain, Animation Speed and Pause Animation, each slider able to follow the music), parallax and user text. See [Library and Installed](Library-and-Installed#the-details-panel).
- **Details Only** (⇧⌘D) narrows the window to the Details panel, so you can tune a scene while it plays. See [Library and Installed](Library-and-Installed#details-only).
- **[Scene Edit / Export](Scene-Inspector)** shows every object and lets you edit it live.
- The **[Wallpaper Editor](Wallpaper-Editor)** makes your own version of a scene, or a new one.
- **[Performance settings](Settings-Performance)** trade quality for speed.

## Limits

- `application` wallpapers are not supported.
- Scene support is broad but still growing. A wallpaper that stalls or crashes the app is skipped on the next launch and marked in the library (see [Troubleshooting](Troubleshooting)).
- Performance, quality and anti-aliasing settings are designed for scenes and have limited effect on video and web wallpapers.
- Known gaps are tracked in [Roadmap and known issues](Roadmap-and-Known-Issues).

Read more (for developers): [Scene pipeline](Scene-Pipeline), [Shader translator](Shader-Translator), [Particles](Particles), [Models, puppets and lighting](Models-Puppets-and-Lighting), [SceneScript runtime](SceneScript-Runtime)

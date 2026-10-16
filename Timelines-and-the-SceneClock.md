# Timelines and the SceneClock

How scene time works in Open Wallpaper Engine: one clock per wallpaper instance, and Wallpaper Engine's timeline animations evaluated on it. The evidence and plan are in [`docs/timeline-plan.md`](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/timeline-plan.md).

## The SceneClock

Every wallpaper instance has its own `SceneClock`: seconds since its scene loaded, as a double. Every consumer of scene time reads it: keyframe animations, `g_Time`, particles, scripts, camera shake and parallax. Audio smoothing takes its rate.

It advances like WE's main loop:

1. The frame's wall time is clamped to 0.0001…0.25 s.
2. It is multiplied by the **playback rate** (WE's `rate` ÷ 100, at least 0.1; OWE's **Animation Speed** property) and clamped again.
3. The clock wraps back to 0 after 432 000 s (five days).

A rate change affects only the next step, so animations never jump.

### Pausing

A pause **eases** the rate to 0, as WE does (a fraction of the gap each frame), and the displays stop drawing only once it has reached 0. This applies to the app's Pause, to the [playback rules](Displays-and-Playback-Rules) pausing every display a wallpaper shows on, and to the pause while the screen is locked or another user is switched in (WE's session notifications), which combines with the rules (a stricter rule such as Stop still wins). A single display paused while others play the same instance freezes at once, since its frames are the instance's.

The Animation Speed is read from the instance's own property store (`ScenePlaybackSpeed`). Sound layers' timers take the scene step.

## Timelines

`SceneAnimationSet` holds every property timeline of one instance, keyed by site (owner and property):

- Sites: a layer's fields, its particle overrides, its effects' fields, their materials' constants, and the scene's `general` settings.
- Each animation's **clock owner** is its parent, else itself; the owner's clock advances once per frame by `delta × rate`, firing the events it crosses.
- Each animation samples its own channels on the owner's clock every frame.
- WE's format: Bézier handles, per-frame samples, **single / loop / mirror** modes, `startpaused`, `wraploop`, `relative`, linked clocks.

Priority: the timeline beats the static and user value; a script's return wins for its frame. Animated `visible` stays undrawn, as in WE.

The maths match a float32 reference model of WE's evaluation **bit for bit** (`Scripts/timeline-reference.py`).

### Animation layers

A model's or puppet's animation layer can have timelines of its own (its `blend` or `rate` keyed to a named timeline). They run with the wallpaper's other timelines: scripts start them with `getAnimationLayer(name).getAnimation(name).play()` (and `pause`, `stop`, `setFrame`), and their events reach the object's scripts. Puppet Warp clips key a bone's Opacity and Depth offset, and a clip's Frame offset starts it that many frames in.

### In the Wallpaper Editor

**View › Low FPS Simulation** caps the canvas's instance at WE's 22 frames a second (`SceneWallpaperInstance.frameRateCap`), so timelines and scripts can be checked at a slow computer's rate. **Stop Preview** in the script editor holds the canvas's scripts, and **Run Preview** starts them again from the beginning.

### Texture animations

Sprite sheets (`TEXS` frames, on layers, effects and materials) have one clock per texture, one step per frame, with the script overrides `rate`, `pause`, `stop`, `setFrame` and `join` (`SceneTextureAnimations`).

### Script API

`IAnimation` on objects, effects, materials and the scene; `thisScene.getAnimation(name)`; `getTextureAnimation`; `animationEvent({name, frame}, value)` delivered to the owner's scripts.

## Cost

The library's timelines cost under 4 µs a frame: no allocation or keyed lookup per timeline per frame, and a channel's frames are solved when asked. `TimelineCostTests` reports it (`OWE_TIMELINE_COST_REPORT`).

## Tests

`SceneRenderPrimitivesTests` (the clock), `ScenePlaybackEaseTests`, `TimelineRenderTests`, `TimelineLibrarySweepTests`, `TimelineLibraryRenderTests`, `AudioSpectrumTests.testPlaybackRateScalesTheAnalyzersStep`.

User guide: [Scene wallpapers](Scene-Wallpapers) and [Displays and playback rules](Displays-and-Playback-Rules)

# Roadmap and known issues

A summary of [`docs/roadmap.md`](https://github.com/deepratna-awale/wallpaper-engine-mac/blob/deepratna/feature-work/docs/roadmap.md) and the open items across the design documents. The order of work: finish what is **most implemented** first, then what is partly implemented, then what isn't; within each area, smaller items first.

## Done

- Audio capture lifecycle, translator regressions, stable signing, no permission prompt spam.
- Guidelines, reorganisation, tests and CI.
- Effects and shaders through WE's own shaders, with the in-process compiler and the pipeline binary archive.
- Composition, fullscreen and solid layers; `_rt_FullFrameBuffer`; effects on text; object draw order.
- User properties on every field, per-wallpaper stores, sidebar conditions, web properties and audio.
- Parent transforms, image alignment, WE's text layout and colour; Retina scene targets.
- **SceneScript** (WP0–WP11 and their gaps): one runtime per instance, sound layers, `createLayer`, JIT.
- **Timelines** (T0–T7): WE's format and maths bit for bit, the script API, sprite sheets.
- **Particles**: children, instance overrides, audio response, collision, WE's defaults, GPU stage batching, the particle budget.
- **Lighting**: lights, lit images, bloom, HDR and display HDR, volumetrics, reflections, shadows.
- **3D models and puppets**: `.mdl`, perspective cameras, depth, skinning, morph targets, root motion, bone physics, attachments, planar reflection.
- **One instance per wallpaper** across displays; per-display pause; the maximized-window rule.
- **Resolution settings**: Texture Resolution, Render Resolution, Scene Detail.
- WE's assets from the user's Steam copy, SteamCMD installed by the app, 15 translations, Liquid Glass.

> [!NOTE]
> Some headings in `docs/roadmap.md` (areas 6 and 7) and the status line of `docs/models-plan.md` predate the model and puppet work; the git history and the "Where we stand" table in `models-plan.md` show them implemented.

## Next

1. **WE-authored values everywhere**: audit and fix remaining invented constants.
2. **Shaders**: base image materials fully through WE's shaders for every layer; geometry-shader emulation coverage.
3. **Particles through WE's `genericparticle` materials** everywhere (blend modes, sprite/trail options, refraction); simulating in the system's units under a scaled object.
4. **The animation-layer API** completion for puppet and model animations.
5. **A shader-compiler helper process**, so a hung compile can be recovered without a restart.
6. **Music-sync settings keyed by stable identity**, not the path.
7. **Text with effects, blend modes or emoji** through WE's font path.
8. A performance pass (frame time, load time, memory) after each area.

## Known open issues

| Issue | Area |
|---|---|
| Clear, ambient and skylight colours are decoded but not applied | Lighting |
| Lit particles don't bind the shadow atlas | Lighting |
| The shadows setting has no UI control (stays at Medium) | Settings |
| A property change on a particle system rebuilds the content, restarting the particles | Particles |
| Particle velocities/gravity aren't scaled by the object's scale (WE simulates in the system's units) | Particles |
| Boids and an instanced rope's neighbour search are O(n²) | Particles |
| Effects on solid layers run on their 1×1 texture (WE uses the layer's size) | Effects |
| Layers without effects have no mipmap level (minification aliases); Desktop resolution could use a sharper upscale | Rendering |
| Scene audio cache names use `hashValue` (random per launch), so copies accumulate in Caches | Audio |
| Pipeline compiles are unbounded, with no eviction or retry | Shaders |
| The text cache clears completely past 128 entries and thrashes with animated scale | Text |
| Objects without an `id`: the parent link can be lost | Format |
| Dead `_owe_effect_*` UI code; toggling parallax triggers a full rebuild | UI |
| A particle rate bound to a script can cost 0.5–4 ms a frame | SceneScript |
| Where WE fills `g_PointerState`'s other components is unknown | Built-ins |
| Placeholders in the UI: Application Rules, presets Load/Save/Share, Assign Hotkey, Related Wallpapers, Report & Block, Source filter, some General › Advanced options | UI |
| `application` wallpapers | Out of scope |

Blocked on WE ground truth: see "needs WE ground truth" in `docs/test-risks.md`.

User guide: [Troubleshooting](Troubleshooting)

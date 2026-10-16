# Models, puppets and lighting

The 3D side of the scene engine: `.mdl` models, perspective cameras and depth, puppet warp, skinning and morph targets, scene lights, shadows, planar reflections, bloom and HDR, fog and volumetrics. The evidence and plans are in [`docs/models-plan.md`](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/models-plan.md) and [`docs/lighting-plan.md`](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/lighting-plan.md).

## 3D models

| Feature | Status and where |
|---|---|
| `.mdl` parsing | Meshes (`MDLV`), skeletons (`MDLS`), animations (`MDLA`), morph data (`MDMP`) and the other chunks, across the versions in use (`Scene/Format/Model`, `MDLParseTests`) |
| Model objects | Every model object draws at its place in the object loop, culled by its bounding sphere (`SceneModelBuilder`, `SceneModelRenderer`); script clones draw too |
| Materials | WE's model shaders (`generic4` and others) through the translator, with engine combos and pass state (`ModelMaterialPlan`). A material with several passes draws each one in order, over what the one before drew, with that pass's own shader, textures, constants, blending, depth and cull state; a later pass that can't be made is logged and left out. A mesh lacking data its shader reads is skipped only when the wallpaper ships that shader itself, as WE skips it. |
| Fur | `fur4` (and any model shader with an `INSTANCECOUNT` combo) draws every shell: one instanced draw of *Fur quality* instances (5, 9, 13 or 21), each pushed further out along the normals, as `fur4.vert` reads `gl_InstanceID` |
| Skinning, animation layers, root motion | Models posed while visible, `g_Bones` at WE's rounded `BONECOUNT`, the script layer API, root motion (`SceneRootMotion`) |
| Morph targets | Morph textures, up to 11 active targets, MDLA morph tracks, `setBlendShapeWeight` (`SceneMorphTargets`) |
| Attachments | On models and puppets, through their hierarchies |
| Cursor events and hit boxes | `cursorEnter`, `cursorLeave`, `cursorMove`, `cursorDown`, `cursorUp` and `cursorClick` fire on a model layer's scripts, hit tested as `wallpaper64.exe` does: against the model's box through its world matrix (WE places it from 0 to the model's size from its origin), nearest object first. In perspective scenes the cursor is a ray from the camera's eye, so 3D-placed images and text are hit where they are drawn. A rig with per-bone hit boxes names the bone in `CursorEvent.hitBox` on clicks, releases and drags (not hover). `solid` and `disablepropagation` apply to models as to images. |
| Scripted moves | An animation layer's own timelines (its `blend` or `rate` keyed to a named timeline) run with the wallpaper's other timelines, and their events reach the object's scripts |
| Perspective in 2D | A model or layer whose `perspective` is on (authored or by script) draws through WE's temporary perspective camera in a 2D scene |

### Perspective scenes

- `general.orthogonalprojection` decides orthographic or perspective; missing, `null` and zero sizes are perspective (1920×1080).
- `SceneCamera`: reversed-Z, right-handed, WE's defaults and fov clamp. Camera layers with their paths, scene camera paths and `camerafade`.
- WE's 4×4 transform hierarchy with `origin.z` and `scale.z`.
- A depth buffer with WE's reversed depth; each draw sets its depth and cull state. Draw order follows `transparentsorting`/`customsortorder`.
- 2D images and text in a perspective scene draw through the camera; fullscreen layers stay in screen space.

## Puppet warp

- Puppet rigs from `.mdl`: the mesh draws the layer's image through WE's combos, posed by its animation layers every visible frame (`ScenePuppet`, `ScenePuppetAnimator`).
- Triangles are wound the way WE's editor winds them facing the viewer, so a puppet whose material culls back faces shows; a mirrored puppet is still culled, as in WE.
- A bone's keyed Opacity fades its part, and a keyed Depth offset moves a part in front of or behind the others while the clip plays. A clip's Frame offset starts that many frames in.
- Puppets are hit by the cursor through their image's rectangle, as WE tests them; a rig's per-bone hit boxes name the topmost limb in `CursorEvent.hitBox`.
- Particles collide with a puppet's bones (see [Particles](Particles)).
- **Bone physics**: spring and rigid bones, gravity, limits and impulses, checked frame by frame against a WE capture of an editor-made rope. The scene's gravity and wind (`general` Physics options, WE's simplex-noise wind) are decoded; in WE only Puppet Warp's rope simulation uses them (bone springs and models keep their own gravity), so nothing draws differently yet.
- Attachments: a layer attached to a rig bone draws from it.
- The script API: animation layers, bones, attachments.

## Importing models

The Wallpaper Editor compiles FBX and OBJ files into `.mdl` as WE's resource compiler does (`OWEModelImport`, `ModelCompiler`, read with ufbx in `Vendor/ufbx`); `WEDefaultProjectModelTests` compares the output with WE's default projects' models (27 of 34 meshes match). User guide: [Model import](Model-Import); details: [`docs/model-import.md`](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/model-import.md).

## Lighting

| Package | What it does |
|---|---|
| Light format and values | Point, spot, tube and directional lights decoded; fields are live (scripts, timelines) (`SceneLight`, `SceneLightValues`) |
| `LightingV1` | WE's generated lighting code and the `LIGHTS_*` combos (`LightingV1Require`, `SceneEngineCombos+Lighting`) |
| Light packer | Packs the frame's lights into WE's budget (`SceneLightPacker`, `SceneFrameLighting`) |
| Lit image layers | Layers whose material sets `LIGHTING` or `REFLECTION` draw through their material with the packed lights, including the prelit path |
| Light cookies | `SceneLightCookie` |

## Shadows

- `_rt_shadowAtlas` with WE's shelf packer, growth and map sizes (`SceneShadowAtlas`).
- Spot, point (cube) and cascaded directional shadow views with WE's snap and bias behaviour (`SceneShadowViews`, `SceneShadowPass`).
- Casters draw their `[PASS] shadow` variants; lit models, images and volumes read the atlas.
- Quality comes from the **Shadows** setting (Disabled…Ultra, default Medium) in [Settings › Performance](Settings-Performance).

## Reflections

- `_rt_MipMappedFrameBuffer` and the **Reflections** setting: a `REFLECTION` layer draws through its material.
- **Planar `_rt_Reflection`** (`ScenePlanarReflection`): a mirrored pass drawing models, images, texts and particle systems.

## Bloom, HDR and display HDR

- WE's LDR bloom chain: its own four util passes (`SceneBloomChain`).
- With `bloom`, `hdr` and post-processing **Ultra**, a scene draws into float targets with `HDR=1` and blooms through WE's HDR mip chain (`SceneHDRChain`).
- **Ultra (Display HDR)** on a display with EDR headroom outputs WE's display-HDR combine as EDR (`SceneDisplayOutput`, `DisplayHDRSupport`).

## Fog and volumetrics

- Distance and height fog from the scene's settings (`SceneFogSettings`, fog combos).
- Volumetric point and spot lights through WE's util passes (`SceneVolumetrics`, `SceneVolumetricLight`); quality from the **Volumetrics** setting; 3D scenes read the scene's depth.

## Verification

These areas were checked against WE's own shipped shaders, the binary's behaviour (described in the plans, not reproduced here) and WE capture projects (the "MG" and "GP" ground truths). Tests include `ModelLibraryRenderTests`, `ModelGroundTruthLibraryTests`, `MDLLibrarySweepTests`, `ModelMaterialSweepTests`, `ScenePuppetReferenceTests`, `ScenePlanarReflectionObjectTests`, `SceneDisplayOutputTests` and `LightingFrameBenchmarkTests`. See [Testing](Testing) and [WE-fidelity principles](WE-Fidelity-Principles).

## Open points

- Earlier gaps are now handled: clear, ambient and skylight colours are applied (`g_LightAmbientColor`, `g_LightSkylightColor`, `SceneFrameLighting`), lit particles read the shadow atlas, and a particle system's perspective flag draws it through a perspective camera in an orthographic scene.

See [Roadmap and known issues](Roadmap-and-Known-Issues).

User guide: [Scene wallpapers](Scene-Wallpapers)

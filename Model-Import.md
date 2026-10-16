# Model import

The [Wallpaper Editor](Wallpaper-Editor) imports 3D models from **FBX** and **OBJ** files, as Wallpaper Engine 2.3 and later do, and turns them into model layers. The **Model Editor** then configures an imported model's animations, attachments, events, bone physics and materials.

## Importing a model

- **Add Layer › Model…** lists the wallpaper's models, the ones you imported (**Imported**) and Wallpaper Engine's. **Import FBX or OBJ…** picks a model file, imports it and adds a model layer that draws it.
- Or drop an FBX or OBJ file on the canvas or the asset browser. In a 2D scene the model lands at the drop point.

The new layer has scale 1. In a 2D scene it is placed at the scene's centre (or the drop point); in a 3D scene, at the camera's centre.

As Wallpaper Engine's docs advise: use FBX, or OBJ for simple models without animation, with −Z forward and +Y up, and keep the textures beside the model.

## What is compiled and kept

The model file is compiled into Wallpaper Engine's own model format (`.mdl`), the way Wallpaper Engine's resource compiler writes it:

- Polygons are split into triangles; normals, tangents and texture coordinates are made as Wallpaper Engine's importer makes them, and identical corners are joined.
- A static model's parts are merged per material.
- A rigged FBX keeps its bones (with the nodes above them), its skin weights and every animation, sampled at the file's frame rate.

Kept with the editor's edits (never in the wallpaper's own files until you save):

- the source file (and an OBJ's `.mtl`),
- its configuration, `models/<name>.json` (normals, tangent space, a second UV set, clips, events, attachments, bone constraints),
- the compiled model,
- one material per mesh material, through Wallpaper Engine's `generic4` shader, with its texture.

A texture the model names that isn't beside it is reported, and that material draws white until you choose one. **Clean Project…** keeps an imported model's materials, configuration and sources.

Checked against the models in Wallpaper Engine's default projects, whose sources ship beside the compiled files: 27 of their 34 meshes come out with Wallpaper Engine's format, vertices and triangles (7 byte for byte, the rest within 0.0002 in their floats). The other 7 differ in which of two near-equal corners are joined.

## The Model Editor

A model layer's inspector has **Configure Model…** for models imported from FBX or OBJ ("Models imported from FBX or OBJ files can be configured."). Its tabs are Wallpaper Engine's:

| Tab | What it edits |
|---|---|
| **Animation** | The model's animations, with **Add Clip** and **Add FBX File…** (more animations of the same skeleton). Each clip has its start and end frame, frame offset, frame rate, loop, mirror or single playback, Match loop, and root motion with its bone and axes. A clip or animation can be played on the layer. |
| **Attachments** | Named points on bones (**Add Attachment**), with their **Origin** and **Angles**, to hang other layers from |
| **Events** | Named frames of an animation or clip (**Add Event**). Scripts receive them as `animationEvent`. |
| **Constraints** | Each bone's physics, with Puppet Warp's presets: spring or rigid, per-axis rotation and position, gravity, **Copy** and **Paste** |
| **Materials** | What Wallpaper Engine's Advanced Texture Settings does: the shader (**Generic**, **Foliage**, **Fur**, **Chroma**), its options (lighting, reflection, rim lighting, toon shading, tint mask, fog…), its textures (albedo, normal map, the PBR map's metallic, roughness, reflection and emissive channels…) and its values, all read from the shader |

**OK** compiles the model again and points every layer drawing it at the new one, as one undo step.

Wallpaper Engine 2.8 has Blend Layers and Transitions tabs switched off, so they aren't here either.

## What isn't read

Wallpaper Engine's importer also reads Collada (`.dae`), glTF, Blender (`.blend`), `.3ds` and `.lxo` files. Open Wallpaper Engine reads only FBX and OBJ; export other formats to FBX first.

FBX and OBJ files are read with the bundled [ufbx](https://github.com/ufbx/ufbx) library (v0.23.1, MIT licence), on your Mac; nothing is downloaded.

Read more (for developers): [Models, puppets and lighting](Models-Puppets-and-Lighting) and the repository's [docs/model-import.md](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/model-import.md)

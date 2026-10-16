# Shader Editor

The **Shader Editor** edits the shaders of an editable effect in the [Wallpaper Editor](Wallpaper-Editor), as Wallpaper Engine's editor does. Wallpaper Engine's shaders are written in its own HLSL-style dialect; Open Wallpaper Engine translates them to Metal on your Mac when a scene loads, and the Shader Editor checks your edits the same way.

## Editable effects

Only an effect made in the editor, or one the wallpaper marks as editable, has shaders you can change. To make one, open **Add Effect…** in a layer's inspector and use its effect actions:

- **New** makes an editable effect from Wallpaper Engine's blank effect (read from your copy of Wallpaper Engine's assets).
- **Duplicate** copies the selected effect, built-in or the wallpaper's own.

Both ask for a unique name. The new effect is added to the layer and listed under **My Effects**. Its files are kept with the edits: undoable, in the draft, and written by **File › Save** or into a wallpaper saved with **Save as New Wallpaper…**.

## Opening a shader

An editable effect's section in the inspector lists its **Shaders** (its vertex and fragment shaders), each with **Edit**. The shader opens docked under the canvas, which keeps running.

The editor highlights Wallpaper Engine's shader dialect: keywords, types, its functions (such as `texSample2D`, `mul` and `CAST3`) and GLSL's, the engine's `g_*` constants and `a_*` attributes, preprocessor lines and annotations.

**Completion** (⌥⎋ or F5) offers the dialect's words, the functions and constants of Wallpaper Engine's headers, and the shader's own names.

## Snippets

The **Snippets** menu has Wallpaper Engine's menus. Each snippet is written where Wallpaper Engine writes it, with its annotation:

| Menu | Choices |
|---|---|
| **Replace Shader** | Wallpaper Engine's basic and masked effect shaders (Basic Effect Vertex Shader, Basic Effect Fragment Shader, Masked Effect Vertex Shader, Masked Effect Fragment Shader), read from your copy of Wallpaper Engine |
| **Add Include** | `common.h`, `common_blending.h`, `common_fragment.h`, `common_vertex.h` |
| **Add Constant** | General, View, Texture Sampler (the next free `g_Texture<n>`, up to Wallpaper Engine's 10), Texture Info, Audio |
| **Add Variable** | Slider Float, Slider Int, Linked Sliders, Color Picker, UV Position Picker, Knob, Combo - Checkbox, Combo - 2 Options, Combo - 3 Options |

## Applying and errors

- **Apply** (⌘↩) writes the shader into the edits as one undo step, and the canvas rebuilds it ("Rebuilding shaders").
- **OK** applies and closes the editor; **Cancel** drops what you haven't applied and closes it.

Each edit is checked as the scene loader translates it. An error shows on its line of the file you edit. As in Wallpaper Engine, **View Errors** shows the translated shader and the translator's errors, with the failing line marked.

The effect's controls in the inspector follow your edited annotations at once.

## Shader Options

An editable effect also has **Shader Options**, Wallpaper Engine's material properties, for each of its materials:

| Option | Choices |
|---|---|
| **Blending** | Normal, Translucent, Additive, Alpha to coverage |
| **Culling** | No cull, Normal |
| **Depth test** | On or off |
| **Depth write** | On or off |

Depth test and Depth write are available only with Normal or Alpha to coverage blending, and Depth write only with Depth test on, as in Wallpaper Engine. Each change is one undo step, and the canvas draws with it.

Read more (for developers): [Shader translator](Shader-Translator)

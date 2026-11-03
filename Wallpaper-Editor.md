# Wallpaper Editor

The **Wallpaper Editor** makes your own version of a scene wallpaper, in the spirit of Wallpaper Engine's editor: add and arrange layers, add effects and particle systems, animate a timeline, write SceneScript, author user properties and make the library thumbnail. Select a scene in the library and click **Edit Wallpaper** in the bottom bar, or choose **Window › Wallpaper Editor** (⌥⌘E). Only scene wallpapers can be edited.

<img src="images/wallpaper-editor.jpg" alt="The Wallpaper Editor" width="720">

<a href="https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/media/demo/wallpaper-editor.webm"><img src="images/demo-wallpaper-editor.webp" alt="Moving a layer and opening its effects (demo clip)" width="720"></a>

## Drafts and saving

The editor works on a **draft**. Your edits show in the editor's canvas and can all be undone, but nothing else runs them (the desktop, the screen saver, playlists) until you save.

| Command | What it does |
|---|---|
| **File › Save** (⌘S) | Makes the changes the wallpaper's. Every display showing the wallpaper then shows them. |
| **Save as New Wallpaper…** (⇧⌘S) | Adds a new wallpaper with your edits to the library. The original stays as it was last saved, and you go on editing it. |
| **Revert to Saved** | Asks "Revert to the Saved Version?", then drops every change since the last save. You can undo this. |

Closing or quitting with unsaved changes asks to save them. A draft survives a crash: the editor offers to resume it.

Edits are kept beside the wallpaper, never in its files.

## Layers

**Add Layer** (+ in the toolbar) has Wallpaper Engine's Add Asset choices:

| Item | What it adds |
|---|---|
| **Image…** | One or more pictures, with the [image importer options](#image-importer-options) |
| **Text** | A text layer, or a ready-made **Clock** or **Date** |
| **Sound…** | A sound layer |
| **Light** | A **Point Light**, **Spot Light**, **Tube Light** or **Directional Light**. A 2D scene's new point light has radius 500 and intensity 10, at the view's centre; a 3D scene's has radius 5 and intensity 5. |
| **Model…** | A 3D model: the wallpaper's own, the ones you imported (**Imported**) or Wallpaper Engine's. **Import FBX or OBJ…** imports a model file; see [Model import](Model-Import). |
| **Solid Color** | A layer of one colour |
| **Solid Placeholder** | Wallpaper Engine's replaceable solid layer (white, 256 × 256) |
| **Composition Layer**, **Fullscreen Layer** | Layers that draw what is below them, for effects |
| **Full Composition Layer** | 2D scenes only: covers the whole wallpaper with what was drawn before it |
| **Camera** | A camera layer framing what the scene's camera frames, so the view doesn't move |
| **Preset…** | Wallpaper Engine's presets that add layers: Clock and 3D Clock, Countdown and the Light Shafts shapes |

Particle systems have their own toolbar menu, **Add Particle System**: **Blank Particle System**, or **Particle Systems and Presets…** for Wallpaper Engine's catalog.

A layer's context menu (in the layer list or on the canvas) has **Rename**, **Duplicate**, **Delete**, **Arrange**, **Align to Scene**, **Group**, **Ungroup**, **Move Into Group** and **Move Out of Group**, plus Wallpaper Engine's commands:

| Command | What it does |
|---|---|
| **Center** | Moves the layer to the centre of the scene |
| **Align with Background** | Puts an image Wallpaper Engine cropped on import back where it was on the full picture |
| **Rotate CW**, **Rotate CCW** | Turns the layer 90° clockwise or counter-clockwise |
| **Copy Transforms**, **Paste Transforms** | Copies one layer's position, angles and scale onto another |
| **Move to Custom Position…** | Moves a top-level layer to the row you choose in the layer list |
| **Copy All Effects**, **Paste All Effects** | Copies a layer's effects onto another layer |

An effect's menu in the inspector has **Copy Effect**, **Paste Effect**, **Paste Effect Settings** (onto the same effect on another layer) and **Duplicate Effect**.

### Selecting several layers

- **Shift-click** or **⌘-click** adds a layer to the selection, on the canvas or in the layer list.
- **Drag from an empty place** on the canvas to select the layers the marquee touches.
- **Option-click** picks the layer under the selected one, where several are stacked.

Dragging, the arrow keys, **Delete** and **Duplicate** act on every selected layer, each as one undo step.

## Gizmos

The canvas's handles have Wallpaper Engine's modes, in the canvas's upper left corner:

| Mode | Handles |
|---|---|
| **Multi** | 2D scenes: every handle together |
| **Translate** | Arrows that move the selection along x or y, or freely from the centre |
| **Rotate** | A ring that turns the selection (hold Shift for 15° steps) |
| **Scale** | A handle per axis and a centre that scales evenly |

Click the active mode again to hide the handles. **World Space** and **Local Space** choose whether Translate's and Rotate's handles follow the scene's axes or the layer's own. Translate starts in World Space and Rotate in Local Space, and each mode keeps its choice.

In a 3D scene the gizmo sits on the selected object as the scene's camera shows it, with handles along x, y and z. The scene opens in Translate, and clicking near an object's origin selects it.

### Effect gizmos

While an effect is open in the inspector, its own handles show on the layer, as Wallpaper Engine draws them:

- **Perspective**: the four corners (also Clouds, Reflection, Cursor Ripple and Light Shafts in perspective).
- **Spin** and **Twirl**: the centre, size and ellipse.
- **Swing**: the hinge, centre and page.
- **Advanced Fluid Simulation**: the point and line emitters, with their size and direction (only the emitters its settings turn on).

A setting the shader marks as a position is a point on the canvas, and X and Y in the inspector. A setting marked as a direction is a dial. A setting a user property sets is shown but can't be dragged. Each drag is one undo step.

## The View menu

| Item | What it does |
|---|---|
| **Reset Camera** | Fits the scene in the canvas again |
| **Preview Aspect Ratio** | 4 : 3, 16 : 10, 16 : 9 or 21 : 9, for the desktop preview |
| **Show Desktop Preview** | Frames what a display of the Preview Aspect Ratio shows of the scene, dimming the rest |
| **Show Phone Preview** | Frames what an upright phone shows |
| **Show Grid** | Draws a grid on the scene |
| **Show Selection Box** | Turns the selected layer's outline off or on |
| **Show Debug** › **Show Particle Collision** | Draws the particle systems' collision planes, spheres and rectangles |
| **Show Debug** › **Show Particle Control Points** | Draws the particle systems' control points |
| **Low FPS Simulation** | Runs the canvas at Wallpaper Engine's 22 frames per second, to see how the wallpaper behaves on a slow computer |

The grid, the previews and Low FPS Simulation are also buttons beside the canvas's zoom. The handles hide while a preview is on. Your choices are kept between windows.

## Effects

**Add Effect…** in a layer's inspector opens Wallpaper Engine's effect catalog, with previews. Its effect actions add two ways to make an effect whose shaders you can change:

- **New** makes an editable effect from Wallpaper Engine's blank effect.
- **Duplicate** copies the selected effect, built-in or the wallpaper's own.

Both ask for a unique name and add the new effect to the layer. **My Effects** lists them first, with the wallpaper's own editable effects. **Delete** removes one you made in the editor; layers that use it keep it, as in Wallpaper Engine.

An editable effect's section in the inspector lists its **Shaders**, each with **Edit**, which opens the [Shader Editor](Shader-Editor). Its **Shader Options** set each material's **Blending** (Normal, Translucent, Additive, Alpha to coverage), **Culling** (No cull, Normal), **Depth test** and **Depth write**. Depth test and Depth write are available, as in Wallpaper Engine, only with Normal or Alpha to coverage blending.

## Scene Options and Project Settings

With nothing selected, the inspector shows the scene's settings in Wallpaper Engine's groups:

| Group | Settings |
|---|---|
| **General** | Background, ambient and sky reflection colours, transparent object sorting |
| **Bloom** | On or off, strength, threshold, tint; Ultra post-processing (HDR) with its strength, threshold, smoothing, scatter and iterations |
| **Camera** | FOV, near and far Z, zoom, camera shake and camera parallax with their settings |
| **Distance Fog**, **Height Fog** | The fog's settings |
| **Physics** | Gravity direction and strength; wind on or off, direction and speed |

**Project Settings** edits the title (Save as New Wallpaper suggests it, and File › Save writes it into a wallpaper of your own) and the scene's resolution. A setting a user property sets shows which property.

With nothing selected, the inspector also has **Scene Depth Parallax**: with the **Depth Map Generation** plugin (Settings › Plugins), it makes a depth map of the whole scene on your Mac and applies Wallpaper Engine's Depth Parallax effect to it. A layer's **Create Mask from Depth Map** turns its depth map into the layer's opacity or the mask of one of its effects. Without the plugin, both offer **Install Depth Map Generation**.

## Image layers

An image layer's inspector groups its settings as Wallpaper Engine's does:

- **Parallax Depth** in the transform, while the scene's camera parallax is on (for a layer without a parent).
- **Brightness** in Appearance.
- **Miscellaneous**: Perspective Rendering, Enable Click Events, Disable Click Propagation, Copy Background (composition and fullscreen layers) and Alignment.
- **Texture** › **Clamp UVs**.
- **Lighting & Reflections**, for layers drawn with Wallpaper Engine's generic image shaders: Lighting, Reflection, the normal map, and the material's roughness, metallic, specular tint, emissive colour and brightness, and reflectivity. The edited material is kept with the draft, never written into the wallpaper's files.
- **Normal Map**, with **Generate…** and **Remove** (see [Image Editing](#image-editing)).

### Image importer options

Adding images (**Image…**, the asset browser's **Import**, or a drop on the canvas) first asks, as Wallpaper Engine's importer does:

| Option | Choices |
|---|---|
| **Format** | High Quality - Uncompressed (RGBA 8888), the default; Good Performance - Minor Compression (DXT5); High Performance - Medium Compression (DXT1); High Quality - Uncompressed Dual Channel (RG 88); High Quality - Uncompressed Single Channel (R 8) |
| **Pixel Art Optimization (Disable Bilinear Filtering)** | Keeps hard pixel edges |
| **No Mip Maps** | No smaller copies of the texture |
| **Clamp UVs** | On by default |
| **Crop transparent area** | With a **Padding**; the layer is the cropped size, which draws faster |
| **Normal Map** | **Select Normal Map…** imports one beside the image |

With the defaults, a PNG or JPEG is kept as it is. Any other choice writes a Wallpaper Engine texture. An **animated GIF** becomes a sprite sheet with its frames' timing, several images can be imported with **Import as image sequence** and a **Frame duration**, and an **MP4** becomes a video image layer.

## Sound layers

A sound layer's inspector lists its samples and edits the mode (Loop, Random, Single), the volume, the random mode's minimum and maximum time, **Mute in Editor**, **Start Silent**, and **Spatialization** with its attenuation start distance and attenuation. A volume a user property sets shows which property.

## Project tools

The asset browser lists the project's files in Wallpaper Engine's folders (**Textures**, **Materials**, **Models**, **Particles**, **Sounds**, **Fonts**). Its **Project** menu has:

- **New Material…**: asks "Enter filename for the new material:" and creates `materials/<name>.json` in the edits.
- **Clean Project…**: lists the editor's files that nothing uses any more, for you to check, then moves them to the Trash.
- **Clean Local Storage**: clears what the wallpaper's SceneScripts stored in `localStorage`; the canvas's scripts start again from nothing.

An image layer's context menu has **Edit with External Image Editor**: the picture opens as a PNG in the app you choose (asked the first time, or with **Choose External Image Editor…**), and each save there comes back as the layer's image, one undo step each.

## Image Editing

An image layer's context menu has **Image Editing**, with Wallpaper Engine's tools. As in Wallpaper Engine, they work only on an image layer without effects. Everything runs on your Mac.

- **Foreground Separation**: mark the foreground and background with a brush, or outline it with a polygon, and tune it with Wallpaper Engine's Fine-tuning. macOS finds the objects in front first, so a picture is often separated before you draw anything. OK replaces the layer's picture with the background (the separated area filled from around it) and adds the foreground as a new layer just above it.
- **Character Sheet Creation**: splits a cut-out character into limbs in Wallpaper Engine's hierarchy, each separated with the Foreground Separation tools. OK lays the pieces out on one texture, replaces the layer with it and opens Puppet Warp on the sheet.
- **Normal Map Generation** (the inspector's **Normal Map** › **Generate…**): Wallpaper Engine's generator, with its Shape and Details options and a preview. OK makes the map the layer's normal map, and turns Lighting on when neither Lighting nor Reflection is, since Wallpaper Engine draws a normal map only with one of them.

## Thumbnail

The toolbar's **Thumbnail** menu makes the library thumbnail from the canvas, as Wallpaper Engine's snapshot tool does:

- **Take Snapshot** draws the scene's centre square (up to 1024 pixels) as `preview.jpg`.
- **Record GIF** records a looping `preview.gif` in the **GIF Format** you pick: 256×256 at 25 FPS for 2 seconds, 256×256 at 12 FPS for 4 seconds, or 128×128 at 25 FPS for 8 seconds, each with dithering enabled or disabled. It is made smaller until it fits Steam's 1 MB.

The result shows with **Use** and **Discard**. Save as New Wallpaper gives the new wallpaper the thumbnail in use, and File › Save writes it into a wallpaper of your own. Without one, the wallpaper keeps its own preview.

## Show Stats

The toolbar's **Show Stats** menu shows Wallpaper Engine's per-frame statistics over the canvas: **Never**, **Auto** (the default: only the numbers past Wallpaper Engine's limits) or **Always**. It lists FPS, GPU time, active texture memory (red past 400 MB), dynamic lights (past 6), script execution time (past 10 ms), expensive and very expensive effects, draw calls, primitives, shader programs (past 100), framebuffer copies, particle count, memory and simulation time, render target changes (past 100), video textures (past 3) and clipping mask passes.

While the readout is on screen the canvas draws every frame, so the numbers are a frame's. Scene Edit / Export shows a compact readout of FPS, GPU time and texture memory under its preview.

## The script editor

A field's script opens in the script editor, docked under the canvas, with completion of SceneScript's API. Its menus are Wallpaper Engine's:

- **Snippets**: **Insert Function** (every callback, documented for the field's type), **Insert Property** (Slider, Checkbox, Text, Color, Combo), **Import Base Module** (Color, Math and Vector Utilities), **Import Custom Module** (the other modules of Wallpaper Engine's scripts) and **Replace Script**: Rainbow Color, Flicker, Drag & Drop, Click Play Sound, Rotation, Rotation Pivot, Screen Bounce, Audio Factor, Click Wiggle, Cursor Avoid and Cursor Follow.
- **Edit**: **Format Document**, **Comment Selection** (⌘/), **Uncomment Selection** (⌥⌘/) and the **SceneScript Documentation**.
- **Apply** (⌘↩) runs the script in the wallpaper.
- **Stop Preview** stops the canvas's scripts (every field goes back to its authored value) and **Run Preview** starts them again from the beginning.

The **Console** shows `console.log` and `console.error`, with **Clear Log on Run** and **Auto Scroll**, kept between sessions. Scripts that ask `engine.isRunningInEditor()` get true on the canvas.

## User properties

**User Properties** in the toolbar adds, edits and arranges the wallpaper's user properties. Besides Checkbox, Slider, Color, Combo, Text Input, File, Folder and Label, it creates the types Wallpaper Engine's editor does:

| Type | What it does |
|---|---|
| **Texture** | Lets the user pick a picture or video for a layer. **Bind to Layer** links a layer's texture to it; it lists the layers that follow it. |
| **User Shortcut** | A file, folder, website or command the user assigns; scripts open it. **Bind to Layer** shows its icon on the layer. |
| **Group** | Folds the properties after it, up to the next group, as in Wallpaper Engine's sidebar |

A **Folder** has a **Fetch Mode**: **On Demand** (the default) or **All**. A **File** has a **File Type**: **Any File**, **Image** or **Video**.

## New wallpapers

**Add Wallpaper › New Wallpaper…** in the library opens Wallpaper Engine's welcome page and template wizard:

- **From a Picture** makes a scene the picture fills, with its **Title** and **Scheme Color** (the picture's dominant colour to start). A picture that isn't a display size gets Wallpaper Engine's advice and **Resize Picture**, to one of Wallpaper Engine's sizes in the picture's shape (Widescreen, Ultra Widescreen, Dual Monitor, Triple Monitor, Portrait Monitor / Phone), the largest it fills marked **(Recommended)**. A portrait picture is warned about.
- **From a Template** makes Wallpaper Engine's **Empty** scene at a size, or a copy of one of the 2D scene templates, with each picture it asks for replaced.
- **Import Folder** makes a web wallpaper of a folder with an `index.html`, or imports a wallpaper's folder (with its `project.json`) as it is.

New wallpapers go into the [Wallpaper Storage](Wallpaper-Storage) folder with a preview, and a new scene opens in the Wallpaper Editor.

## What needs Wallpaper Engine's assets

Some tools read files from your copy of Wallpaper Engine (installed in Settings › Assets; see [Wallpaper Engine assets](Wallpaper-Engine-Assets)):

- Add Effect's catalog, and **New** in the effect actions (Wallpaper Engine's blank effect).
- **Preset…** in Add Layer.
- Wallpaper Engine's models in **Model…**.
- The Shader Editor's **Replace Shader** snippets.
- The script editor's **Replace Script** snippets (the editor's own versions stand in where Wallpaper Engine has none) and **Import Custom Module**.
- **From a Template**'s 2D scene templates.

## See also

- [Model import](Model-Import): FBX and OBJ models and the Model Editor
- [Shader Editor](Shader-Editor): editable effects' shaders
- [Scene Edit / Export](Scene-Inspector): live edits and exports

Read more (for developers): [Scene pipeline](Scene-Pipeline), [SceneScript runtime](SceneScript-Runtime) and [Architecture](Architecture)

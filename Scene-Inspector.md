# Scene Edit / Export

**Scene Edit / Export** (formerly the Scene Editor (Live), and before that the Scene Inspector) shows every object in a scene wallpaper (layers, effects, particle systems, models, sounds), lets you inspect their textures, shaders and properties, and edit them **live** while the wallpaper plays. Every export happens here too. Open it with **Scene Edit / Export** in the Details panel, or **Window › Scene Edit / Export** (⌥⌘I) for the wallpaper on screen.

<img src="images/scene-editor-live.jpg" alt="Scene Edit / Export on its Wallpaper tab" width="720">

<a href="https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/media/demo/scene-edit.webm"><img src="images/demo-scene-edit.webp" alt="Changing versions and layers live on the desktop (demo clip)" width="720"></a>

## Modes

The **Mode** tabs in the toolbar switch what you edit. A scene shows all four. A video opens on Screen Saver, iPhone & iPad Export and Android Export (it has no Wallpaper tab); a web wallpaper shows Wallpaper, with Android Export unavailable, as in Wallpaper Engine.

| Mode | What it does |
|---|---|
| **Wallpaper** | Edits the running wallpaper |
| **Screen Saver** | Edits its own copy: layers on or off, adjustments and user properties for the screen saver alone. **Set as Screen Saver** makes this version the screen saver, drawn live; **Stop Using as Screen Saver** goes back to the desktop's wallpapers. A video is set as the screen saver as it is. See [Screen saver](Screen-Saver). |
| **iPhone & iPad Export** | Previews the scene as an iPhone or iPad lock screen and exports a Live Photo |
| **Android Export** | Frames the scene for an Android device and exports a `.mpkg` for Wallpaper Engine's Android app |

The Screen Saver and export modes edit their own copy, so your desktop doesn't change. In the export modes, the toolbar's **Export Settings** button (a share icon) holds the export settings, Save, Send and **Export More with These Settings…**, which exports other wallpapers from the library with the same settings; the right-hand panel is the selected layer's **Layer Adjustments**. Android Export starts on **Dynamic (Balanced)**, as Wallpaper Engine's dialog does.

<img src="images/scene-editor-screen-saver.jpg" alt="The Screen Saver tab" width="720">

<img src="images/scene-editor-iphone-ipad.jpg" alt="The iPhone &amp; iPad Export tab" width="720">

<a href="https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/media/demo/live-photo-export.webm"><img src="images/demo-live-photo-export.webp" alt="The iPhone &amp; iPad Export tab rendering a Live Photo (demo clip)" width="720"></a>

<img src="images/scene-editor-android.jpg" alt="The Android Export tab" width="720">

<a href="https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/media/demo/android-export.webm"><img src="images/demo-android-export.webp" alt="Android Export settings (demo clip)" width="720"></a>

In the Android Export tab, **Send over Wi-Fi…** (also **File › Send Android Exports over Wi-Fi…** and the menu bar menu) opens one window with your whole list of Android exports: pick packages, add `.mpkg` files and share. The phone downloads them from your Mac: scan the QR code or open the address (`owe-fileshare.<your Mac's name>.local`) in the phone's browser, on the same network. Sharing stops 15 minutes after the last request, or with **Stop Sending**.

<img src="images/send-over-wifi.jpg" alt="Send over Wi-Fi, with the QR code and address blurred" width="456">

## Layout

| Area | Contents |
|---|---|
| **Sidebar** | **Versions** (one dropdown per property that picks a version, such as Language or Clock Location) and **Scene Objects**, the scene's hierarchy as the Wallpaper Editor lists it, groups as folders. Each object has a kind icon and a visibility switch (Hide/Show object). A search field at the top filters by name, kind, paths, effects and parameters; **⌘K** focuses it. |
| **Detail** | The selected object's type, source, material, textures (decoded previews), shaders and effects, plus JSON editors |
| **Move & Align** column | Toggled from the toolbar; moves, sizes and aligns the selected object |
| **Toolbar** | The sidebar toggle (⌃⌘S), the mode tabs, **Copy Path** (copies the wallpaper folder; shows "Copied"), **Reset Edits** (Wallpaper) or **Export Settings** (export tabs), and the right-hand panel's toggle at the far right |

Under the preview, a compact readout shows the FPS, GPU time and texture memory, red when a number is past Wallpaper Engine's limit (the Wallpaper Editor's **Show Stats** has the full list).

The window is at least 1120 × 560.

## Editing effects

For each effect on the selected object:

- An **enable** checkbox and an info tip.
- A disclosure with the effect's **mask preview**.
- **Combos** (shader options) with grouped choices and their requirements.
- **Colour pickers**, **sliders** (with a linked X/Y toggle for vectors) and number fields.
- **Sync to Music** and **Music Amount**, to drive a parameter from audio.

A parameter the author bound to a user property keeps that binding and shows no inspector control, as in Wallpaper Engine's editor. Edit it in Details instead. An edit under a timeline or script replaces only the static value; the animation still runs.

## Editing objects

- **Object Properties** JSON editor with **Save**.
- **Particle System** and **Material** JSON editors with **Save**.
- **Layer Details** for video layers.
- **Use This Version** when a scene has several versions.

## Move & Align

| Control | What it does |
|---|---|
| **Move Element** | Position readout and arrow buttons |
| Arrow keys | Move the selected object while the detail or the Move & Align column has focus: 10 px, **Shift** 50 px, **Control** 1 px |
| **Size** | 0.05× to 5×, with **Reset to 1x** |
| **Blend mode** | For image layers |
| **Align Element** | Horizontal Left/Center/Right, vertical Top/Center/Bottom |

## Undoing edits

- **Reset Edits** (toolbar) asks "Reset Scene Edits", then drops every edit (object JSON, origin, scale, visibility, package-file JSON, effect overrides and their music sync). The wallpaper's properties are kept.
- **Reset** in the Details panel resets the properties **and** the scene edits. See [Library and Installed](Library-and-Installed).

Edits are stored per display, like properties (see [Displays and playback rules](Displays-and-Playback-Rules)).

> [!NOTE]
> Wallpaper Engine has no equivalent of Scene Edit / Export; it is an OWE tool. Its edits live in OWE's settings, never in the wallpaper's files (except renaming the title in Details). To make your own version of a wallpaper (add layers and effects, import models, animate a timeline, write SceneScript or shaders), use the [Wallpaper Editor](Wallpaper-Editor) (**Edit Wallpaper** under the library grid, or **Window › Wallpaper Editor**, ⌥⌘E). It edits a draft that only its canvas runs: **File › Save** (⌘S) makes the changes the wallpaper's, **Save as New Wallpaper…** (⇧⌘S) adds a new wallpaper with them, and **Revert to Saved** goes back to the last save. Its edits are kept beside the wallpaper, never in its files.

<img src="images/wallpaper-editor.jpg" alt="The Wallpaper Editor" width="720">

Read more (for developers): [Scene pipeline](Scene-Pipeline) and [Architecture](Architecture) (`Scene/UI`)

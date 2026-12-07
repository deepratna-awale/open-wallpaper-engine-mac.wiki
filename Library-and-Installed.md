# Library and Installed

The **Installed** tab is your wallpaper library: every wallpaper in your [storage folder](Wallpaper-Storage), shown as a grid with filters on the left and a **Details** panel on the right. This page covers browsing, folders, filtering, searching, the Details panel, resetting properties and deleting.

<img src="images/library.jpg" alt="The Installed tab with the Details panel" width="720">

<a href="https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/media/demo/hero.webm"><img src="images/demo-hero.webp" alt="Setting a wallpaper from the library (demo clip)" width="720"></a>

## The main window

The toolbar holds five tabs: **Installed**, **Discover**, **Workshop**, **Downloads** and **Playlists**. Its buttons show or hide the filter sidebar and the Details panel, open **Add Wallpaper** (**+**, see [Importing wallpapers](Importing-Wallpapers)), **Displays** ([Display Settings](Displays-and-Playback-Rules)) and **Settings**.

> [!TIP]
> Closing the main window unloads the library to save memory while the wallpapers keep playing. Reopen it from the menu bar, the Dock, or Applications and Spotlight; the library loads as soon as the window is on screen. With **Show in Dock** and **Show in Menu Bar** both off ([Settings › General › macOS](Settings-General#macos)), the app keeps running in the background once its windows close.

## What is listed

Installed lists what Wallpaper Engine lists: items whose `project.json` type is scene, video, web or application.

- **Asset packs** (Workshop items with `"category": "Asset"` and no type) and items downloaded **only as another wallpaper's dependency** stay on disk, where wallpapers can use them, but are not listed. Downloading such an item yourself lists it.
- Application wallpapers are listed (as in WE) but cannot play.

## The grid

| Action | How |
|---|---|
| Select and inspect | Click a tile |
| Add to or remove from the selection | ⌘-click or ⌃-click |
| Select a range | ⇧-click |
| Select everything the folder shown lists (after search and filters) | ⌘A, or **Edit › Select All** |
| Open the preview window | Double-click |
| Move wallpapers into a folder | Drag a tile (or the selection it is in) onto a folder tile or a breadcrumb |
| Change tile size | Right-click the background › **View › Icon Size**: Small, Medium, Large or XL |
| Open the folder | Right-click › **Open in Finder**, or the background's **Open All in Finder** |
| Create a playlist from the selection | **Create Playlist** under the grid |
| Edit the selected scene | **Edit Wallpaper** under the grid opens the [Wallpaper Editor](Wallpaper-Editor) |

Each tile shows its preview (animated GIF previews play while the app is active; in Low Power Mode only the tile under the pointer plays), its title and its tags. The wallpaper on screen is outlined. A tile with a **warning triangle** was flagged by safe restart (see [Troubleshooting](Troubleshooting)). The whole library is one scrolling grid, folders first; animated previews play only while on screen. Dragging a tile moves wallpapers, not the window: the window moves by its title bar and toolbar. Files dragged from Finder onto the grid still import.

### Tile context menu

- **Set as Wallpaper** applies it, as **Set as Wallpaper** in Details does
- **Set as Screen Saver** makes it the screen saver at once, with its default settings (see [Screen saver](Screen-Saver))
- **Play in Window ›**: **Full HD Preview**, **Phone Preview** or **Maximized Preview** (see [Play in Window](Play-in-Window))
- **Add to Playlist ›** (the selection, or this tile; "Create a playlist first" if you have none)
- **Unsubscribe** / **Unsubscribe Selected (N)**
- **Add to Favorites** / **Remove from Favorites**
- **Move to Folder ›** (a folder, or **Top Level**) and **Create Folder**, which makes a folder in the folder shown, moves the wallpaper (or the selection) into it and asks for its name
- **Assign Hotkey…**: a system-wide shortcut that sets this wallpaper on the display that was selected when you assigned it. Once assigned, the menu shows **Hotkey: ⌃⌥1** (for example) with **Change Hotkey…** and **Remove Hotkey**. See [Menu bar and keyboard shortcuts](Menu-Bar-and-Keyboard-Shortcuts#hotkeys).
- **Open in Workshop** (Workshop items)
- **Related Wallpapers ›**: **Browse All by** the author, and **Browse Presets** (Workshop items)
- **Report…** opens the item's Workshop page, where you can report it to Steam
- **Open in Finder**

## Folders

As in Wallpaper Engine, the Installed tab can sort wallpapers into folders.

- **Create Folder…** in the grid's context menu (or the button under the grid) makes a folder in the folder shown. Folders can nest.
- Folders show first in the grid and open with a click. The breadcrumbs (and ⌘[) go back up.
- A folder's menu has **Rename…**, **Change Icon**, **Change Color** (Wallpaper Engine's icons and colours), **Move to Folder** and **Remove Folder…**. Removing a folder puts its wallpapers back at the top level; no wallpaper is deleted.
- Move wallpapers by dragging them onto a folder or a breadcrumb, or with **Move to Folder** in their menu. A folder can be dragged into another (never into itself). The target is highlighted while you hover. A wallpaper is in one folder at most.
- Search and filters apply within the folder shown.
- Folders are kept with your settings by the same keys as favourites, so a Workshop wallpaper downloaded again goes back into its folder. They travel with **Export Settings…**.
- Wallpaper Engine's own folders can be imported; see [Wallpaper Engine assets](Wallpaper-Engine-Assets#wallpaper-engine-folders).

## Search and sort

- The **search field** matches the title, type, description, tags, Workshop ID and folder name.
- **Sort By**, in Wallpaper Engine's order: **Name**, **Rating**, **Favorite** (your favourites first, each part by name), **File Size**, **Date Downloaded** and **Last Updated** (the most recently updated Workshop items first, by Steam's update time when the app has read it and otherwise by when the item's folder last changed; local wallpapers last). The direction button toggles **Ascending**/**Descending** and reverses every sort. Both are remembered.
- **Refresh** rescans the library.

## Filters

Show the filter sidebar with the toolbar button or **View › Show Filter Results** (⌃⌘S). **Reset Filters** clears everything. Every choice is remembered.

<img src="images/library-filters.jpg" alt="The filter sidebar" width="720">

| Section | Options | How it matches |
|---|---|---|
| **Show Only** | Approved, My Favourites, Mobile Compatible, Audio Responsive, Customizable | Narrow the list to those wallpapers |
| **Type** | Scene, Video, Web, Application | Any checked type |
| **Category** | Wallpaper, Preset | Ordinary wallpapers, or Workshop presets of another wallpaper |
| **Age Rating** | Everyone, Partial Nudity (Questionable), Mature | Any checked rating; falls back to the rating tag when `project.json` has none |
| **Resolution** | Groups for Widescreen, Ultra Widescreen, Dual Monitor, Triple Monitor, Portrait, and other resolutions, each with **All**/**None** | A wallpaper matches when one of its tags is a checked resolution |
| **Tags** | WE's genres (Abstract, Anime, Landscape, Nature, Pixel art, Sci-Fi, …) with **All**/**None** | Any checked genre (OR) |
| **Source** | Shown but not yet active | – |

Within a group, any checked option matches. Groups narrow the results together. A group with everything checked doesn't filter; one with nothing checked matches nothing.

> [!NOTE]
> The tags come from the wallpaper's `project.json` and, for Workshop items, from Steam. When `project.json` has at most one tag, OWE fetches the item's Workshop tags in the background (only with the [Steam login](Steam-Login)) and remembers them for offline use. The Workshop tab has an extra **Match all (AND) / Match any (OR)** toggle for genres; see [Steam Workshop](Steam-Workshop).

## The Details panel

Select a wallpaper to see it in **Details**:

- **Preview**, **title** (double-click to rename; Return saves it to `project.json`), **author** (click to see their Workshop items), favourite heart with subscriber count, **type** and **size on disk**, and **tag pills** (hover a tag to remove it, "+" to add one).
- **Set as Wallpaper** applies it to the displays selected in Display Settings. **Delete** (trash) removes it.
- **Set as Screen Saver**, below it, makes it the screen saver. It is disabled, with the reason, where it can't apply; a web wallpaper without the Chromium engine shows **Install the Chromium Engine** under it. When the wallpaper is the screen saver, the button reads **Screen Saver** with a checkmark, with **Stop Using as Screen Saver** beside it. See [Screen saver](Screen-Saver).
- **Scene Edit / Export** opens it in [Scene Edit / Export](Scene-Inspector), where every export (Android, iPhone & iPad) and the screen saver's own version happen. **Edit Wallpaper**, under the grid, opens the selected wallpaper in the [Wallpaper Editor](Wallpaper-Editor).
- **Properties**: Age Rating (local wallpapers), **Placement** (Fill, Fit, Center, Stretch, Zoom); for videos **Volume**, **Video Speed** and **Audio Speed** with a link toggle; for scenes a **missing dependencies** banner (**Download All**) and **Scene Music** with its volume.
- **Wallpaper Settings**: the properties the author exposed (sliders, checkboxes, lists, text, colours, file and folder pickers), each with an optional **Sync to Music** and amount. Double-click a slider to reset it. Titles and choices the author translated show in the app's language (see [Languages](Languages#what-is-translated)). Two kinds need you to choose something:
  - A **texture** property shows a file row: the picture (PNG, JPEG…) or video (MP4, MOV) you pick replaces that layer's image, and a video plays. With nothing picked, the layer keeps its own image.
  - A **user shortcut** shows what it is bound to, and **Assign Shortcut** offers Wallpaper Engine's choices: **Open File**, **Open Folder**, **Open Website** or **Run Command**, with Test, Clear and Apply. Clicking the wallpaper's element then opens the file in its default app, the folder in Finder, the website in your browser, or runs the command in zsh with your login environment. Only you bind one: the author's value, presets and Share JSON never do, and a binding copied from another Mac stays blocked until you assign it again.
- **Web engine** (web wallpapers): **Automatic** (Chromium only for a page that needs it, when the engine is installed), **WebKit** or **Chromium**. See [Web wallpapers](Web-Wallpapers).
- **User Scene Settings**: OWE's own settings, which Wallpaper Engine doesn't have: Mouse Parallax and its amount, user text, and the **User Adjustments** (scenes, and videos drawn by the Metal renderer):
  - **Hue**, **Saturation**, **Color Pop** (keeps the colour you pick, with the colour well or the eyedropper, and turns the rest grey) and **Dim**.
  - **Bloom** (a glow of its own, whether or not the scene has bloom) and **Blur** (Wallpaper Engine's Blur effect).
  - Wallpaper Engine's **Tint** (with **Tint Color**), **Local Contrast**, **Chromatic Aberration**, **VHS** and **Film Grain** effects.
  - **Animation Speed** and **Pause Animation**, which holds the wallpaper's frame as pausing playback does.

  Every slider has **Sync to Music**. The adjustments draw as one layer over the finished wallpaper, made only once one leaves its default, so at their defaults the wallpaper looks exactly as Wallpaper Engine draws it. Every colour setting in Details has an **eyedropper** beside it, which picks a colour from anywhere on screen.
- **Your Presets**: **Save** stores the current properties and Scene Edit / Export edits under a name; **Import…**, **Paste JSON** and **Import from Wallpaper Engine config.json…** bring presets in. An imported preset never sets the wallpaper's file and folder properties: those paths are another computer's. Each preset can be **Applied**, **Renamed**, **Exported**, shared (**Share JSON…**, **Copy JSON**), **Applied to All Wallpapers…** or **Deleted**. **Reset** returns the properties to their defaults.

### Details Only

**Details Only** (the button beside Details in the Installed toolbar, or **View › Details Only**, ⇧⌘D), as in Wallpaper Engine, narrows the window to the selected wallpaper's Details panel where it was on screen, so you can change its settings while it plays in view on the same desktop. **Wallpaper Explorer** in its toolbar (or ⇧⌘D again) brings back the whole window at its earlier size. Closing the window, switching tabs, Show Filters or Find also leave it.

### Reset to defaults

**Reset** asks for confirmation ("Reset Properties", naming the wallpaper and the displays it reaches), then returns every property the panel shows to its default, as Wallpaper Engine's reset does:

- Wallpaper Settings go back to the author's `project.json` values; User Scene Settings to OWE's defaults.
- Music sync on a property is dropped, and so are the wallpaper's **scene edits** (Scene Edit / Export's).
- It resets the displays an edit would reach: all of them while [properties are synced](Displays-and-Playback-Rules), otherwise the selected display(s).
- Video Volume/Speed/Placement, Scene Music and Sync Video to Music keep their values.

The running wallpaper updates at once.

## Deleting wallpapers

- **One wallpaper:** the trash button in Details, or **Unsubscribe** in the context menu. Choose **Delete Immediately** or **Move to Trash**.
- **Several:** select them, then **Delete Selected (N)** in the toolbar or **Unsubscribe Selected (N)**. Choose **Delete All N Immediately** or **Move All N to Trash**.
- Deleting a wallpaper also removes the **dependency-only** Workshop items nothing else in your library uses (and logs it).

## Related pages

- [Importing wallpapers](Importing-Wallpapers) and [Wallpaper storage](Wallpaper-Storage)
- [Steam Workshop](Steam-Workshop) and [Playlists](Playlists)

Read more (for developers): [Architecture](Architecture) and [UI, localization and settings storage](UI-Localization-and-Settings-Storage)

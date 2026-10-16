# Importing wallpapers

Besides the [Steam Workshop](Steam-Workshop), you can add wallpapers from folders, zip files, video files and web links, or make a new one from a picture or a template. Imported and new wallpapers go into your [storage folder](Wallpaper-Storage). Most ways start from the toolbar's **Add Wallpaper** menu (**+**).

## Ways to import

| Source | How |
|---|---|
| **A picture or a template** | **+ › New Wallpaper…** (see [below](#new-wallpaper)) |
| **A wallpaper folder** (with a `project.json`) | Toolbar **+ › Open Wallpaper…**, or **File › Import Wallpaper from Folder…** (⌘I). You can select a single wallpaper folder or a parent folder holding several. |
| **A `.zip` package** | Toolbar **+ › Open Wallpaper…** (it accepts folders and zip files), or drag it onto the grid. OWE extracts the wallpapers inside. |
| **A video file** (MP4, MOV, M4V) | Toolbar **+ › Add Video Wallpaper…**, or drag it onto the grid. |
| **A video or image URL** | Toolbar **+ › Add Video/Image URL…**. Enter an `http` or `https` link ending in a supported extension. |
| **Drag and drop** | Drop a wallpaper folder (copied into the library), a `.zip` (imported) or an MP4/MOV/M4V (video wallpaper) on the grid. Anything else shows an alert. |
| **A Workshop collection** | Toolbar **+ › Import Workshop Collection…**: paste a collection link, choose the items to download, and optionally make them a playlist. |
| **A Steam library** | Toolbar **+ › Import from Steam Library…**: copies the wallpapers of Wallpaper Engine on Windows, in a CrossOver bottle or on a Boot Camp disk. |
| **Another folder** | **Settings › Assets › Library Folders › Add Folder…** lists a folder's wallpapers in Installed without copying them. |
| **Manually** | Copy wallpaper folders into the storage folder, then **Refresh**. |

### Supported URL extensions

| Kind | Extensions |
|---|---|
| Video | `mp4`, `mov`, `m4v`, `webm` |
| Image | `png`, `jpg`, `jpeg`, `gif`, `heic`, `webp` |

If the link isn't valid, the sheet says "Enter a valid HTTP or HTTPS image/video URL." or "The URL must end in a supported image or video extension." Images are turned into a scene, so the effect stack applies to them as well.

## New Wallpaper…

**+ › New Wallpaper…** is Wallpaper Engine's editor welcome page and template wizard. It has three tabs:

| Tab | What it makes |
|---|---|
| **From a Picture** | A scene the picture fills, with a **Title** and a **Scheme Color** (the picture's dominant colour to start). A picture that isn't a display size gets Wallpaper Engine's advice and **Resize Picture**, to one of WE's sizes in the picture's shape (the largest it fills is recommended); it is scaled to cover that size and cropped to the centre. A portrait picture is warned about. |
| **From a Template** | Wallpaper Engine's **Empty** scene at a size you enter, or a copy of one of the 2D scene templates of your Wallpaper Engine copy, with each picture the template asks for replaced by one you choose. Templates need the [Wallpaper Engine assets](Wallpaper-Engine-Assets#what-the-wallpaper-editor-uses). |
| **Import Folder** | A web wallpaper from a folder with an `index.html`, or a wallpaper's folder imported as it is. |

**Create** puts the new wallpaper in the Wallpaper Storage folder with a preview, and a new scene opens in the [Wallpaper Editor](Wallpaper-Editor).

## Converted wallpapers

Wallpapers are **unpacked into plain files** when imported. The original package (`scene.pkg`) is kept until the wallpaper has rendered from those files, reported no conversion warnings, and no other wallpaper depends on it.

In [Settings › Optimizations](Settings-General#optimizations) › **Converted Wallpapers**:

- **Remove original packages after conversion** removes packages that meet those conditions automatically.
- **Reclaim Now** removes them immediately and reports how many were removed.

## Import errors

| Message | Meaning |
|---|---|
| **Permission Denied** – "doesn't have permission to access the selected folders" | Allow access in System Settings › Privacy & Security, then try again. |
| **No Wallpapers Inside** | The folders don't contain a `project.json`. Check the selection. |

## Unknown content warning

Opening a wallpaper that OWE can't vouch for (an external web page, or a file of an unknown type) shows a warning: "Please be aware of malware." **Proceed** is enabled after a short countdown. **Don't ask again for this wallpaper** trusts its files as they are: after a Workshop update, or anything else that changes them, the warning asks again and says "This wallpaper changed since you trusted it." Renaming or tagging the wallpaper doesn't count. **Help › Debug › Reset All Trusted Wallpapers** undoes every trust.

Read more (for developers): [Architecture](Architecture) (the `Library/` module) and [Scene pipeline](Scene-Pipeline)

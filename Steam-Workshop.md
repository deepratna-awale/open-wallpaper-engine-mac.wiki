# Steam Workshop

The **Workshop** tab lets you browse, search and download Wallpaper Engine wallpapers from the Steam Workshop without leaving the app. Browsing and downloads go through your [Steam login](Steam-Login), and the account **must own Wallpaper Engine**.

> [!NOTE]
> SteamCMD and the Steam Web API key are deprecated and no longer used (since 1.0.0-beta.13). The Steam mobile app login replaces both; see [Steam login](Steam-Login).

<img src="images/workshop.jpg" alt="The Workshop tab" width="720">

## Before you start

| You need | Why | Where |
|---|---|---|
| [A Steam login](Steam-Login) | Browsing, searching and downloads | The Workshop tab, Settings › Assets › Steam Login, or the setup assistant: scan a QR code with the Steam mobile app, or use your password and Steam Guard code |

## Browsing and searching

The **Discover** tab shows Wallpaper Engine's curated Workshop lists, each a row of cards; **See More** opens one as a grid. Its cards work like the Workshop tab's.

- The first visit searches automatically.
- Type in the **search field** and press Return to search from page 1; clearing the field searches again. A phrase you put in quotes is matched as a phrase by Steam.
- Once the search has two words, an **Exact phrase** checkbox appears by the search field: it sends the whole search quoted, so Steam finds the words together and in order.
- **Sort**, in Wallpaper Engine's order: **Top Rated**, **Most Popular (Year)**, **Most Popular (Month)**, **Most Popular (Week)**, **Most Popular (Today)**, **Most Recent**, **Most Up Votes** and **Most Subscriptions**. The tab starts on **Most Popular (Year)**, as Wallpaper Engine does. Changing it searches from page 1. The sorts that belong to a signed-in Steam client (such as My Favorites or Friends' Favorites) aren't offered.
- Results are paged; use the page numbers or **Previous Page** / **Next Page**.
- Click an author (in a card or in Details) to see only their items; the **Author Workshop** chip shows this, and its clear button removes it.
- Each card shows its preview, title, tags and a download control.

## Filters

Open the filter sidebar with the toolbar's sidebar button. It shares its open/closed state with the Installed tab. **Reset Filters** clears everything; every change starts a new search.

| Section | Options |
|---|---|
| **Filter Settings** | **Hide Anime**: leaves out the Anime, MMD, Girls, Guys and Music genres, except those you tick in Genre. It is saved, and Reset Filters keeps it. |
| **Show Only** | Approved, My Favourites, Mobile Compatible, Audio Responsive, Customizable (the same five as the Installed tab) |
| **Rating** | Everyone, Questionable, Mature. **Defaults to Everyone only.** |
| **Type** | Scene, Video, Web, Application |
| **Category** | Wallpaper, Preset |
| **Resolution** | WE's groups: Widescreen, Ultra Widescreen, Dual Monitor, Triple Monitor, Portrait Monitor / Phone, Other, each with All/None |
| **Genre** | WE's genres, with a **Match all (AND)** / **Match any (OR)** toggle in the header |

How they combine:

- Within Show Only, Rating, Type, Category and Resolution, **any** checked option matches.
- Genres combine by the toggle: **AND** needs every checked genre, **OR** any of them.
- The sections narrow the results together.
- A section with nothing or everything checked doesn't filter.

> [!NOTE]
> Steam's API can't combine several required tags reliably, so OWE sends what Steam handles well and checks the rest on the results itself. Only the newest search shows its results, so ticking several genres quickly narrows correctly.

## Downloading

| Action | How |
|---|---|
| Download one | The download button on its card, or right-click › **Download** |
| Download several | Select cards (click, ⌘-click, ⇧-click, or ⌘A for the page shown), then **Download Selected (N)**; more than one asks for confirmation. **Clear selection** deselects. Discover selects the same way (⌘A selects the list opened with See More, or every row of its home). |
| Preview first | Double-click a card. The preview window plays the wallpaper live, with play/pause and volume for videos and **Set Wallpaper**. |
| Set it as your wallpaper or screen saver | Right-click › **Set as Wallpaper** or **Set as Screen Saver**: the item downloads first (with its dependencies, skipped when it's installed already), then is applied, or set as the [screen saver](Screen-Saver) at once with its default settings |
| Add to a playlist or favourites | Right-click the card |

Each card shows the state: preparing, downloading (with status and progress), done (**Downloaded**), failed (with the message) or "Log in to download".

A preview you apply is **moved into your library** without downloading it again.

### The Downloads tab

The **Downloads** tab groups Workshop downloads into **In Progress**, **Queued**, **Failed** and **Completed**, each with a count.

- A row shows the preview, title, author, Workshop ID and size, and while it downloads, the progress, the speed and the time left.
- A failed row shows Steam's message and a **Retry download** button.
- A finished row has **Set as Wallpaper** and **Show in Finder**, on hover and in its context menu.
- The toolbar has **Retry All Failed** and **Clear Completed**.
- A notice says when you aren't logged in to Steam.
- Updates to installed Workshop items (checked at login and every 6 hours) show here too.

## Dependencies

Some Workshop wallpapers need other Workshop items (asset packs, shared effects).

- **Missing dependencies download automatically.** Details also shows a banner ("This wallpaper needs N other Workshop items to render correctly.") with **Download All** and each item's status.
- Items downloaded **only as a dependency** are kept on disk but not listed in Installed. Download one yourself and it becomes yours and is listed.
- When you delete a wallpaper, dependency-only items that nothing else uses are **removed**.
- Every download, dependencies included, lands in the [storage folder](Wallpaper-Storage).

## Your Steam account

With the Steam login, Workshop actions change your Steam account as in Wallpaper Engine: downloading subscribes, **Unsubscribe** unsubscribes, the heart adds or removes a Workshop favourite, and **Rate Up** / **Rate Down** rate an item. Items you subscribe to elsewhere download while the app is open, and installed items are kept up to date. Details: [Steam login](Steam-Login#what-the-login-does-on-your-steam-account).

## Comments

A Workshop wallpaper's details panel has a **Comments** section, collapsed until you open it, with the item's Steam comments and their authors, 20 at a time. Nothing is fetched until you open it.

## Related pages

- [Library and Installed](Library-and-Installed)
- [Playlists](Playlists)
- [Privacy](Privacy)

Read more (for developers): [Workshop and Steam integration](Workshop-and-Steam-Integration)

# Playlists

A **playlist** rotates through a set of wallpapers, on a timer or when a video ends. Playlists live in the **Playlists** tab.

## Creating a playlist

- In the **Playlists** tab, click **+** ("Create playlist"), type a name and press Return (or click the add button).
- Or in **Installed**, select wallpapers and click **Create Playlist** under the grid. A sheet asks for a name and lists the wallpapers; **Save** creates it.
- Add more wallpapers later from a tile's context menu: **Add to Playlist ›**. On the Workshop tab, a card's context menu has the same item.

Choosing a playlist in the list makes it the **active** playlist (it is checked).

## Editing a playlist

Select a playlist to see its detail view:

| Control | What it does |
|---|---|
| **Rotate automatically** | Advances on its own after the wallpaper duration |
| **Shuffle** | Picks the next wallpaper at random |
| **Repeat** | Starts over after the last wallpaper |
| **Change when video ends** | For video wallpapers, advances when the video finishes |
| **Wallpaper duration** | How long each wallpaper shows, 5 seconds to 1 hour. The slider moves in 5 s steps below a minute and 15 s steps above; the label reads e.g. "45s", "1m15s", "1h". |
| **Previous** / **Next** | Jumps manually |
| Item rows | Thumbnail and title, **Move up** / **Move down**, **Remove from playlist** |
| **Delete playlist** (trash) | Asks first: "Its wallpapers stay in your library." |

The default duration is 5 minutes.

## Order and skipping

- Without **Shuffle**, the playlist plays in list order. At the end it stops unless **Repeat** is on.
- With **Shuffle**, the next wallpaper is chosen at random among the playable ones.
- Auto-advance **skips** wallpapers flagged by safe restart (see [Troubleshooting](Troubleshooting)).
- After an unclean exit, the playlist stays paused at launch until you retry.

Read more (for developers): [Architecture](Architecture) (`Library/WallpaperPlaylist`)

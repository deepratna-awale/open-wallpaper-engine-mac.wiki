# Playlists

A **playlist** rotates through a set of wallpapers: on a timer, when a video ends, at login, by time of day or by day of week. Playlists live in the **Playlists** tab.

## Creating a playlist

- In the **Playlists** tab, click **+** ("Create playlist"), or **Create Playlist** while you have none. The new playlist's name is ready to edit.
- Or in **Installed**, select wallpapers and click **Create Playlist** under the grid. A sheet asks for a name and lists the wallpapers; **Save** creates it.
- Add more wallpapers later from a tile's context menu: **Add to Playlist ›**. On the Workshop tab, a card's context menu has the same item.

## The Playlists tab

The sidebar lists your playlists. Each has a cover made from its first four wallpapers, its count of wallpapers, and a mark on the one playing.

Select a playlist to see its page:

| Part | What it does |
|---|---|
| **Cover**, **name**, count | Click the name to rename the playlist. The header also shows how long a round takes, its timing and its transition. |
| **Play** / **Stop** | Shows this playlist on the selected displays and changes the wallpaper automatically, or stops changing it |
| **Shuffle** | Picks the next wallpaper at random |
| **Previous** / **Next** | Jumps manually |
| **Configure** (gear) | Opens **Playlist Settings** (below) |
| Shortcut field | Records a system-wide hotkey that starts this playlist |
| **Delete playlist** (trash) | Asks first: "Its wallpapers stay in your library." |
| **Rotate automatically** | Advances on its own after the wallpaper duration |
| **Repeat** | Starts over after the last wallpaper |
| **Change when video ends** | For video wallpapers, advances when the video finishes (timer playlists) |
| **Wallpaper duration** | How long each wallpaper shows on a timer, 5 seconds to 1 hour. The slider moves in 5 s steps below a minute and 15 s steps above; the label reads e.g. "45s", "1m 15s", "1h". |
| **Wallpapers** | A **Grid** or a **List**, with each wallpaper's type and how long it shows. Drag to reorder. A wallpaper's menu has **Set as Wallpaper**, **Show in Installed**, **Move Up**, **Move Down** and **Remove from playlist**. |

The default duration is 5 minutes. Rotate automatically, Shuffle and Repeat are kept across restarts. Shuffle and Repeat don't apply to a Time of day or Day of week playlist, whose schedule picks the wallpaper.

## Playlist Settings

**Configure** opens Wallpaper Engine's playlist options:

<img src="images/playlists.jpg" alt="Playlist Settings" width="420">

| Setting | What it does |
|---|---|
| **Change wallpaper** | **When logging in**, **On a timer** (with the wallpaper duration), **Time of day** (each wallpaper gets a start time, snapped to 5 minutes), **Day of week** (one wallpaper per day; at most 7) or **Never** |
| **Change wallpaper when a video ends**, **Allow wallpaper to change while paused**, **Always begin with the first wallpaper**, **First wallpaper played at startup only** | Timer options, as in Wallpaper Engine |
| **Transitions** | The transition between wallpapers, with a live preview: none, one of Wallpaper Engine's 27 transitions (Fade, Mosaic, Clouds, Burnt paper, Zipper, CRT, Glass shatter…), or **Random** from a pool you pick (**Enable all** / **Disable all**), over 0 to 3 s |
| **Reset** | Puts every setting back to a new playlist's |

## Order and skipping

- Without **Shuffle**, the playlist plays in list order. At the end it stops unless **Repeat** is on.
- With **Shuffle**, the next wallpaper is chosen at random among the playable ones.
- Auto-advance **skips** wallpapers flagged by safe restart (see [Troubleshooting](Troubleshooting)).
- After an unclean exit, the playlist stays paused at launch until you retry.

Read more (for developers): [Architecture](Architecture) (`Library/WallpaperPlaylist`)

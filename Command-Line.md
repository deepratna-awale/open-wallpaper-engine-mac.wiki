# Command line

Open Wallpaper Engine takes Wallpaper Engine's command-line commands (its `-control` commands), so scripts, launchers and automation tools written for Wallpaper Engine work with small changes. A command goes to the app that is running: start Open Wallpaper Engine first, as Wallpaper Engine needs too.

The full reference is in the repository: [docs/command-line.md](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/docs/command-line.md).

## Running a command

Run the app's executable with `--control` and the command:

```sh
OWE="/Applications/Open Wallpaper Engine.app/Contents/MacOS/Open Wallpaper Engine"
"$OWE" --control pause
"$OWE" --control open-wallpaper --file ~/Wallpapers/Forest/project.json --monitor 1
```

Wallpaper Engine's own spelling works too, so a command copied from a Windows script runs unchanged apart from the executable:

```sh
"$OWE" -control openWallpaper -file "/Users/me/Wallpapers/Forest/project.json" -playInWindow "Left" -width 800 -height 600
```

Commands and option names ignore case, dashes and underscores: `open-wallpaper`, `openWallpaper` and `OPENWALLPAPER` are the same, and so are `--play-in-window` and `-playInWindow`. Put values with spaces in quotes.

## Commands

| Command | Options | What it does |
|---|---|---|
| `pause` | | Pauses every wallpaper (**Pause** in the menu bar menu) |
| `stop` | | Stops every wallpaper: unloads them and shows the desktop picture (**Stop Wallpapers**) |
| `play` | | Plays again after `pause` or `stop` |
| `mute` / `unmute` | | Mutes or unmutes every wallpaper |
| `open-wallpaper` | `--file` (required), `--monitor`, `--location`, `--preset`, `--play-in-window`, `--width`, `--height`, `--x`, `--y`, `--borderless`, `--activate` | Sets a wallpaper on a display (the main display when none is given), or plays it in a window |
| `next-wallpaper` | `--monitor`, `--location` | **Next Wallpaper** on that display, or on every display |
| `close-wallpaper` | `--monitor`, `--location` | Closes the [Play in Window](Play-in-Window) window of that name, or turns the display's wallpaper off. Without either, closes every window and turns every display's wallpaper off. |
| `open-playlist` | `--playlist` (required), `--monitor`, `--location` | Starts the playlist of that name, on that display or on the playlist's own displays |
| `open-profile` | `--profile` (required) | Loads the display profile of that name |
| `apply-properties` | `--properties` (required), `--monitor`, `--location` | Changes the user properties of the wallpaper on that display or in that window (the main display's when neither is given) |
| `hide-icons` / `show-icons` | | Shows the wallpaper above the desktop icons, or below them again |
| `get-wallpaper` | `--monitor`, `--location` | Prints the path of the `project.json` of the wallpaper on that display or in that window (the main display's when neither is given) |

## Options

| Option | Meaning |
|---|---|
| `--file` | The wallpaper's `project.json`, its folder, or a file in its folder (a video's own file). A folder in the library opens with its settings. A web wallpaper must have been trusted once in the app (Set as Wallpaper asks), since the command line can't ask. |
| `--monitor` | A display by number, from 0. The main display (the one with the menu bar) is 0; the others follow in the order macOS lists them. |
| `--location` | A display by its identity: the UUID macOS gives it (as display profiles and an imported Wallpaper Engine `config.json` name it), or its display ID. A split display's region is the identity followed by `/L`, `/R`, `/T` or `/B`. For `close-wallpaper`, `apply-properties` and `get-wallpaper` it can also be a Play in Window window's name. |
| `--preset` | One of the wallpaper's saved presets (Details › **Your Presets**), applied after it opens |
| `--properties` | A JSON object of property names and values, wrapped as Wallpaper Engine wraps it (`RAW~({"rate":10})~END`) or plain. A property's name is its key in `project.json`; a colour is three numbers from 0 to 1 (`"schemecolor":"1 0 0"`). |
| `--play-in-window` | Opens the wallpaper in a window of that name instead of on a display, or shows it in the open window of that name. Wallpaper Engine's context menu uses the name "Wallpaper Pop-out". |
| `--width`, `--height` | With `--play-in-window`: the window's size in pixels (default 1920 × 1080), shrunk to fit the screen if it is larger |
| `--x`, `--y` | With `--play-in-window`: the window's top-left corner, in pixels from the main display's top-left corner (default: centred) |
| `--borderless` | With `--play-in-window`: no title bar or border. Drag it by the wallpaper; close it with `close-wallpaper --location <name>`. |
| `--activate` | With `--play-in-window`: brings the window and the app to the front |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | The command worked. Only `get-wallpaper` prints an answer. |
| 1 | The command failed; why is printed on standard error. |
| 64 | Unknown command or option; the usage is printed. |
| 69 | The app isn't running, or didn't answer within 10 seconds. |

## Examples

```sh
# The wallpaper on the second display, in a script that changes it by time of day
"$OWE" --control open-wallpaper --file "$HOME/Wallpapers/Night/project.json" --monitor 1

# A phone-shaped preview window, then close it
"$OWE" --control open-wallpaper --file "$HOME/Wallpapers/Forest" --play-in-window Phone --width 607 --height 1080 --activate
"$OWE" --control close-wallpaper --location Phone

# Recolour the main display's wallpaper and print which wallpaper it is
"$OWE" -control applyProperties -properties 'RAW~({"schemecolor":"1 0 0"})~END'
"$OWE" --control get-wallpaper
```

## Security

The command line doesn't open a second app: it hands the command to the running app and waits for the answer. Like Wallpaper Engine's command line, any program you run can send these commands, but the app does nothing a command asks that its own controls wouldn't: a web wallpaper still needs your trust first.

MCP clients can control the app in more detail through the **MCP Server** plugin (Settings › Plugins).

See also: [Play in Window](Play-in-Window) and [Menu bar and shortcuts](Menu-Bar-and-Keyboard-Shortcuts)

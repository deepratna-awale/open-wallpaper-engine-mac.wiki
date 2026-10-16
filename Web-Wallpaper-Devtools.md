# Web wallpaper devtools

**Web wallpaper devtools** lets you inspect and debug a web wallpaper while it plays, as Wallpaper Engine's *CEF devtools* do. It works with both web engines: WebKit (the built-in one) and the Chromium engine plugin.

## Turning it on

Open **Settings › Optimizations › Developer Tools** and turn on **Web wallpaper devtools**.

- It is off by default.
- It lasts for this session only: it is never saved, and it turns off when Open Wallpaper Engine quits. The debugging port never opens on its own after a restart.
- Web wallpapers in Chromium reload once when you switch it, to pick it up.

## WebKit wallpapers: Safari

While it is on, web wallpapers drawn by WebKit can be inspected from Safari:

1. In Safari, choose **Develop**, then this Mac, then the wallpaper's page.
2. If Safari has no Develop menu, turn on **Show features for web developers** in Safari's Advanced settings.

## Chromium wallpapers: DevTools

While it is on, the Chromium engine opens Chromium's DevTools on port **9222** of this Mac only (`127.0.0.1`). Open `http://127.0.0.1:9222/` in a browser for the list of web wallpapers, or use Chrome's `chrome://inspect`, which finds port 9222 without being told.

## Open Devtools

**Open Devtools**, below the switch (available while it is on), opens what fits the wallpaper playing:

| Playing | What opens |
|---|---|
| A web wallpaper in Chromium | The page list at `http://127.0.0.1:9222/` |
| A web wallpaper in WebKit | Safari, with a note on where to find the page |
| No web wallpaper | Nothing; it says "No web wallpaper active." |

## Security

The DevTools port listens on `127.0.0.1`, so only programs on this Mac can reach it, not other computers on your network. Any program you run could still connect while it is on, so turn it off when you are done; quitting the app turns it off too.

See also: [Web wallpapers](Web-Wallpapers) and [General, Optimizations, Updates and Privacy](Settings-General)

Read more (for developers): [Video and web internals](Video-and-Web-Internals)

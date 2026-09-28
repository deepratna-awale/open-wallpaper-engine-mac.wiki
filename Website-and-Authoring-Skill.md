# Website and authoring skill

Two things around the app: the project website in `site/`, published with GitHub Pages, and the `owe-wallpaper-author` skill for writing wallpapers with Claude.

## The website (`site/`)

| File | What it is |
|---|---|
| `site/index.html` | The single-page download site: hero, wallpaper types, features, screenshots, install steps, FAQ and credits |
| `site/styles.css` | Its styles, with light and dark themes |
| `site/icon.png`, `site/icon-dark.png` | The app icon |
| `site/screenshots/*.jpg` | Screenshots captured from the app (also used in this wiki) |

Behaviour:

- A **light/dark toggle** follows the system until the visitor picks one; the pick is remembered per browser.
- The **screenshot gallery** opens each image in a dialog.
- The **download button** asks the GitHub API for the latest release and points at its DMG (or zip), with the date and size. Without a release, or if the API is unreachable, it links to the releases page. So publishing a release needs no site redeploy.

### Publishing (`.github/workflows/pages.yml`)

Runs on pushes to `main` that touch `site/**` or the workflow, or manually. It uploads `site/` as the Pages artifact and deploys it (`actions/deploy-pages`). Keep the site's claims in step with the app and this wiki.

## The wallpaper-authoring skill

`owe-wallpaper-author` is a Claude skill (it is installed as a skill, not kept in this repository) for **authoring Wallpaper Engine-format wallpapers that run in OWE**: `project.json` and user properties, `scene.json` layers, materials, built-in and custom effects, particles, text and clocks, timelines, SceneScript, audio-reactive visuals, lights, bloom/HDR, 3D cameras, web and video wallpapers.

| Part | Contents |
|---|---|
| `SKILL.md` | The workflow, a decision tree (video / web / scene), the rules that catch people, and install steps |
| `templates/` | Verified starting points: `scene-image-effect`, `scene-custom-effect`, `scene-particles`, `scene-clock`, `scene-audio-bars`, `scene-timeline`, `web-audio-visualizer`, `video-loop` |
| `reference/` | Scene format, effects, particles, text and timelines, SceneScript, 3D and lighting, shaders, web API, video |
| `scripts/` | `new_project.py`, `validate_project.py`, `make_png.py`, `add_builtin_effect.py` |

It works in Claude Code (writes files, runs the helpers, validates) and in chat (hands over files). Its reference was taken from OWE's loaders, WE's asset annotations and test fixtures.

Key rules it enforces, briefly: 2D scenes need `general.orthogonalprojection`; every object and effect needs a unique integer `id`; bloom is on when `bloom` is absent; built-in effects need their material and shader files in the project; never paste WE's files; `.mdl` models and puppet rigs can't be authored outside WE's editor.

To install a result, see [Importing wallpapers](Importing-Wallpapers). Use a non-numeric folder name (all-digit names are treated as Workshop IDs).

User guide: [FAQ](FAQ)

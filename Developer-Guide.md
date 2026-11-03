# Developer Guide

This track is for people who want to build Open Wallpaper Engine, understand how it works, or contribute. It summarises the design documents in the repository's `docs/` folder and links to them.

> [!NOTE]
> The project's goal: **run every Wallpaper Engine wallpaper except `application`**, faithfully, with fixes that work for all wallpapers and no per-name hacks. Read [WE-fidelity principles](WE-Fidelity-Principles) before changing rendering code.

## Getting started

| Page | Contents |
|---|---|
| [Building and running](Building-and-Running) | Xcode 26.3+, the macOS 26 SDK, the scheme, signing, the screen saver extension, isolated state |
| [Environment variables](Environment-Variables) | Every `OWE_*` variable |
| [Contributing](Contributing) | Where code goes, the rules, commits and PRs |
| [WE-fidelity principles](WE-Fidelity-Principles) | How behaviour is matched to Wallpaper Engine and verified |

## How it works

| Page | Contents |
|---|---|
| [Architecture](Architecture) | Targets, modules, dependency rules, data flow, wallpaper instances, the Wallpaper Editor, the command line, the live screen saver |
| [Scene pipeline](Scene-Pipeline) | Format loaders, values and bindings, the renderer, the effect graph, render targets, text |
| [Shader translator](Shader-Translator) | The HLSL front end, GLSL → SPIR-V → MSL in a helper, combos, caches, the binary archive, the Shader Editor's checks |
| [Particles](Particles) | GPU/CPU simulation parity, children, the budget |
| [Models, puppets and lighting](Models-Puppets-and-Lighting) | 3D models and model import, puppets, cursor hit tests, lights, shadows, reflections, bloom/HDR |
| [SceneScript runtime](SceneScript-Runtime) | JavaScriptCore runtime, object table, extensions |
| [Timelines and the SceneClock](Timelines-and-the-SceneClock) | Timeline evaluation and the per-wallpaper clock |
| [Audio system](Audio-System) | Capture, spectrum, per-consumer clocks, sound layers |
| [Video and web internals](Video-and-Web-Internals) | AVKit, Metal video and HDR, video loading, WebKit WebM, web wallpapers, Chromium mirroring, devtools |
| [Assets system](Assets-System) | The resolver, cache layout, the app's caches, installer, `fill-assets-cache.sh` |
| [Workshop and Steam integration](Workshop-and-Steam-Integration) | The Steam login and `owe-steam-helper`, sorts, downloads, subscriptions and dependencies |
| [UI, localization and settings storage](UI-Localization-and-Settings-Storage) | Liquid Glass, xcstrings, author translations, `UserDefaults.app` |

## Shipping

| Page | Contents |
|---|---|
| [Testing](Testing) | Targeted, library, asset-gated and benchmark tests; CI |
| [Releasing](Releasing) | Signing, notarization, secrets, cutting a release |
| [Website](Website) | `site/` and GitHub Pages |
| [Performance notes](Performance-Notes) | What the optimisation work found and changed |
| [Roadmap and known issues](Roadmap-and-Known-Issues) | What's next and what's open |

## Key documents in the repository

| File | What it is |
|---|---|
| `CONTRIBUTING.md` | The rules for changing the code |
| `docs/architecture.md` | Module layout and invariants |
| `docs/scenescript-plan.md`, `docs/timeline-plan.md`, `docs/lighting-plan.md`, `docs/models-plan.md` | Evidence and plans per area |
| `docs/test-risks.md` | Adversarial risk list for the renderer and shaders |
| `docs/localization-glossary.md` | Terms every translation uses |
| `docs/releasing.md` | The release workflow |
| `docs/model-import.md`, `docs/image-tools.md`, `docs/depth-maps.md` | The Wallpaper Editor's model import, image tools and depth maps |
| `docs/screen-saver.md`, `docs/chromium-engine.md`, `docs/command-line.md`, `docs/mcp.md` | The live screen saver, the Chromium engine, the command line, the MCP Server plugin |

User guide: [User Guide](User-Guide)

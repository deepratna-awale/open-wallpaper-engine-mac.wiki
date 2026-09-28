# Developer Guide

This track is for people who want to build Open Wallpaper Engine, understand how it works, or contribute. It summarises the design documents in the repository's `docs/` folder and links to them.

> [!NOTE]
> The project's goal: **run every Wallpaper Engine wallpaper except `application`**, faithfully, with fixes that work for all wallpapers and no per-name hacks. Read [WE-fidelity principles](WE-Fidelity-Principles) before changing rendering code.

## Getting started

| Page | Contents |
|---|---|
| [Building and running](Building-and-Running) | Xcode 26.3+, the macOS 26 SDK, the scheme, signing, isolated state |
| [Environment variables](Environment-Variables) | Every `OWE_*` variable |
| [Contributing](Contributing) | Where code goes, the rules, commits and PRs |
| [WE-fidelity principles](WE-Fidelity-Principles) | How behaviour is matched to Wallpaper Engine and verified |

## How it works

| Page | Contents |
|---|---|
| [Architecture](Architecture) | Modules, dependency rules, data flow, wallpaper instances |
| [Scene pipeline](Scene-Pipeline) | Format loaders, values and bindings, the renderer, the effect graph, render targets, text |
| [Shader translator](Shader-Translator) | GLSL → SPIR-V → MSL in process, combos, caches, the binary archive |
| [Particles](Particles) | GPU/CPU simulation parity, children, the budget |
| [Models, puppets and lighting](Models-Puppets-and-Lighting) | 3D models, puppets, lights, shadows, reflections, bloom/HDR |
| [SceneScript runtime](SceneScript-Runtime) | JavaScriptCore runtime, object table, extensions |
| [Timelines and the SceneClock](Timelines-and-the-SceneClock) | Timeline evaluation and the per-wallpaper clock |
| [Audio system](Audio-System) | Capture, spectrum, per-consumer clocks, sound layers |
| [Video and web internals](Video-and-Web-Internals) | AVKit, Metal video, WebKit WebM, web wallpapers |
| [Assets system](Assets-System) | The resolver, cache layout, installer, `fill-assets-cache.sh` |
| [Workshop and Steam integration](Workshop-and-Steam-Integration) | SteamCMD, the Web API, downloads and dependencies |
| [UI, localization and settings storage](UI-Localization-and-Settings-Storage) | Liquid Glass, xcstrings, `UserDefaults.app` |

## Shipping

| Page | Contents |
|---|---|
| [Testing](Testing) | Targeted, library, asset-gated and benchmark tests; CI |
| [Releasing](Releasing) | Signing, notarization, secrets, cutting a release |
| [Website and authoring skill](Website-and-Authoring-Skill) | `site/`, GitHub Pages, the wallpaper-authoring skill |
| [Performance notes](Performance-Notes) | What the optimisation work found and changed |
| [Roadmap and known issues](Roadmap-and-Known-Issues) | What's next and what's open |

## Key documents in the repository

| File | What it is |
|---|---|
| `CONTRIBUTING.md` | The rules for changing the code |
| `docs/architecture.md` | Module layout and invariants |
| `docs/roadmap.md` | Order of work and status |
| `docs/progress-snapshot.md` | A dated audit of the engine (2026-09-25) that started the rework |
| `docs/scenescript-plan.md`, `docs/timeline-plan.md`, `docs/lighting-plan.md`, `docs/models-plan.md` | Evidence and plans per area |
| `docs/we-values-audit.md` | Where every WE-authored value comes from |
| `docs/we-reference-report.md` | Comparison of OWE's frames with WE's captures |
| `docs/test-risks.md` | Adversarial risk list for the renderer and shaders |
| `docs/localization-glossary.md` | Terms every translation uses |
| `docs/ui-capabilities.md` | Inventory of every user-facing UI capability |
| `docs/releasing.md` | The release workflow |
| `docs/own-assets-plan.md` | Research on an own shader and asset set (not implemented) |

User guide: [User Guide](User-Guide)

# Environment variables

Every `OWE_*` environment variable in the code. The app reads three; the rest configure tests. Through `xcodebuild`, prefix a test variable with `TEST_RUNNER_` (e.g. `TEST_RUNNER_OWE_ASSETS=…`) so it reaches the test host.

## Read by the app

| Variable | Read by | Effect |
|---|---|---|
| `OWE_ISOLATED_STATE=<tag>` | `AppStorageLocation` | Runs with isolated defaults, folders and keychain services (same as `-OWEIsolatedState <tag>`). See [Building and running](Building-and-Running). |
| `OWE_ASSETS=<folder>` | `WallpaperEngineAssets` | Under XCTest, the **only** source of WE assets (an assets folder or a WE install). A developer's own install or cache never leaks into tests. |
| `OWE_STEAMCMD_SEARCH_ROOT=<folder>` | `SteamCmdLocator` | Redirects every SteamCMD search location except the user's path and the app's own copy, so a development copy behaves as if no SteamCMD were installed |

> [!NOTE]
> `OWE_SHADER_STAGE_VERTEX` and `OWE_SHADER_STAGE_FRAGMENT` appear in `InProcessShaderCompiler.swift` but are C constants of the shader toolchain's interface, not environment variables.

## Test inputs

| Variable | Used by | Meaning |
|---|---|---|
| `OWE_LIBRARY` | Library sweeps and benchmarks (`LibrarySweepTests`, `ParticleSimulationSweepTests`, `TimelineLibrarySweepTests`, `ModelLibraryRenderTests`, `SceneFrameBenchmarkTests`, …) | Overrides the library root(s); several paths separated by `:`. Tests skip without a library (as on CI). |
| `OWE_WORKSHOP` | `MDLLibrarySweepTests`, `TEXSpriteFramesTests`, reference scripts | A Steam Workshop content folder to scan |
| `OWE_WE_INSTALL` | `MDLLibrarySweepTests`, `ModelMaterialSweepTests`, `mdl-reference.py` | A Wallpaper Engine install (for default projects) |
| `OWE_TIMELINE_ITEMS` | `TimelineLibraryScenes` | Comma-separated Workshop IDs to keep |
| `OWE_WE_REFERENCE`, `…_ONLY`, `…_OUT` | `WEReferenceComparisonTests`, `ScenePuppetReferenceTests` | WE's captures folder, the IDs to run, where comparison pictures go |
| `OWE_WE_EXTRAS`, `…_ONLY`, `…_OUT` | `WEExtrasComparisonTests` | Extra WE capture projects, a subset, and output |
| `OWE_MODELS_GT` | `ModelGroundTruthLibraryTests` | Model ground-truth captures |
| `OWE_MG4_VARIANTS` | `SceneRootMotionTests` | Root-motion variant captures |
| `OWE_PARTICLE_FLAGTESTS` | `WEParticleGalleryTests` | A folder of particle flag test projects |
| `OWE_CURSOR_REQUEST` | `WECursorCaptureTests` | The cursor capture request folder |

## Galleries and picture output

| Variable | Used by | Meaning |
|---|---|---|
| `OWE_EFFECT_GALLERY`, `…_ONLY`, `…_OUT` | `WEEffectGalleryTests` | Render every built-in effect; a subset; output folder |
| `OWE_PARTICLE_GALLERY`, `…_ONLY`, `…_OUT`, `…_FRAMES` | `WEParticleGalleryTests` | Render WE's particle presets; a subset (e.g. `fire_1`); output; `1` writes each clip frame |
| `OWE_MODEL_LIBRARY_ONLY`, `…_OUT`, `…_FRAMES` | `ModelLibraryRenderTests` | A subset, a table file, raw last frames and shadow atlases |
| `OWE_GROUND_TRUTH_OUT` | Media thumbnail and model ground-truth tests | Where our frames are written |
| `OWE_REFLECTION_OUT` | `ScenePlanarReflectionObjectTests` | A picture for review |
| `OWE_RT_OUT` | `SceneRegionTransformTests` | Before/after pictures |
| `OWE_DISPLAY_HDR_OUT` | `SceneDisplayOutputTests` | The EDR drawable for review |
| `OWE_PUPPET_OUT` | `ScenePuppetLibraryTests` | Source and drawn images per layer |
| `OWE_SWORD_OUT` | `ScenePuppetCanvasLibraryTests` | Frames as PNG |

## Benchmarks and reports

| Variable | Used by | Meaning |
|---|---|---|
| `OWE_SCENE_BENCH`, `…_SIZES`, `…_MODES`, `…_PASSES` | `SceneFrameBenchmarkTests` | Run on the default scenes or listed IDs; drawable sizes (default 1920x1080 and 4K); render-setting modes (e.g. `half`); time each effect pass (`EffectPassTimer`) |
| `OWE_SCENE_DETAIL`, `…_SIZE`, `…_MODES`, `…_OUT` | `SceneDetailEquivalenceTests` | Compare Match Display with Full detail; drawable (default 3840x2160); modes (`match`, `match+desktop`, `desktop`, `half`); output |
| `OWE_SHARED_BENCH`, `…_SIZES` | `SceneSharedInstanceBenchmarkTests` | One instance on several displays; display sizes (default 2560x1440,1920x1080) |
| `OWE_TEXTURE_BENCH`, `…_SIZE`, `…_PARTICLES`, `…_OUT`, `…_BASELINE` | `SceneTextureLoadBenchmarkTests` | Texture loading; drawable; `0` hides particles; output; an earlier run to compare |
| `OWE_LIGHTING_BENCH` | `LightingFrameBenchmarkTests` | Lighting frame costs |
| `OWE_BENCH_ONLY`, `OWE_BENCH_DETAIL` | `ParticleLibraryBenchmarkTests` | Pick wallpapers; add a row per system |
| `OWE_BENCH_OUT` | Frame, lighting, particle and shared-instance benchmarks | Write the results there |
| `OWE_SCRIPT_COST_REPORT` | `SceneScriptLibraryCostTests` | Write the script cost table |
| `OWE_TIMELINE_COST_REPORT` | `TimelineCostTests` | Write the timeline cost table |
| `OWE_REPLAY_REPORT` | `SceneScriptCorpusReplayTests` | Write the corpus replay report |

See [Testing](Testing) for how these fit together.

User guide: [Troubleshooting](Troubleshooting)

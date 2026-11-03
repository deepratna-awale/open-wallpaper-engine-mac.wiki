# Performance notes

What the optimisation work measured and changed. Figures come from the optimisation plans and the `perf:` commits; they were measured on Apple silicon (an M4 for the 4K runs) and will differ on other Macs.

## Where the time goes

- On a 4K display, **particles** cost 0.2–2.8 ms of GPU a frame in every tested scene; the render thread 0.5–2.5 ms; scripts 0.1–0.4 ms.
- The lag in heavy scenes is **WE effects at the layers' texture size**: e.g. 245–501 megapixels of effect passes a frame on scenes with several very large layers. Without effects every tested scene drew in under 4 ms.
- The heaviest particle wallpaper is **fill-bound** (20 000 refracting rain sprites), not simulation-bound.

## What changed

### Shaders and pipelines
- **In-process glslang and SPIRV-Cross** instead of process spawns: about 90× faster first loads.
- The **MTLBinaryArchive** skips the GPU backend compile of pipelines seen before, written once per compile burst.
- Variants keyed only on the combos their shaders name; precompiled regular expressions; each source analysed once.

### Effects and render targets
- A chain's **static prefix** is kept; ping-pong targets are made on first use; a chain is reused while its live-bound constants hold.
- MetalFX's spatial scaler was removed from Upscaling: measured, it cost more GPU time than drawing natively (5.17–5.30 ms against 1.62 ms at 5120×2880), so Upscaling scales bilinearly.
- **Effect Detail: Match Display** runs effects at on-screen size. GPU ms at a 3840×2160 display, before → full / match / match+desktop: 27.7 → 23.3 / 19.7 / 5.1 on one heavy scene, 30.2 → 30.2 / 10.0 / 4.0 on another.
- A scaled-up composition layer keeps its own buffer size (one 4.1× ring shaded 67 MPix a frame before).
- Render targets are pooled, leased, and evicted by an LRU byte budget (256 MB) and idle time; spare effect targets are kept by bytes, not count.
- Scene-reading effects read the paused scene target; the reflection snapshot shares the mip-mapped buffer (−122 MB at 5K on one scene).
- The scene pass stores samples and depth only when resumed or read; the reflection's depth is memoryless.

### Particles
- GPU stages run for **every system at once**: a small system's fixed cost fell from about 48 µs to 3 µs; library simulations take 0.03–0.27 ms of GPU (was up to 0.43 ms).
- Pipeline keys, uniform members, time of day and sprite axes cached; strips indexed; compaction writes survivors directly; boids read their slice's list; pre-simulation steps skip unused work.
- The **particle budget** thins only scenes above it, counting what emitters keep alive, not only `maxcount`.

### Textures
- R8, RG88 and RGBA8888 `.tex` images upload in their own channels without intermediate copies.
- Layers, particle systems and effect assets loading the same image share one GPU texture.
- **Texture Resolution: High Performance** loads from the second mipmap.

### Scripts and timelines
- JavaScriptCore **JIT**; no per-frame closures or arrays per bound script; unchanged material writes send nothing.
- Timelines under 4 µs a frame for the whole library.

### Multi-display
- **One instance per wallpaper**: two 1080p displays of one scene cost 0.38–0.56 of two renderers' CPU time and mostly 0.25–0.74 of their GPU time (`SceneSharedInstanceBenchmarkTests`).
- **A cloned or stretched web wallpaper runs once in Chromium**, the other displays mirroring its frames: on two displays about 40 % less CPU and GPU and 130 to 380 MB less memory. WebKit still loads a page per display.

### Web
- **Texture Resolution: High Performance draws web pages at half resolution**, as WE's `-halfresolution`: on a test page with CSS animations and a canvas on a 1080p display, the page's GPU time fell by about 18 % in both engines, and its memory by about 50 MB in WebKit and 120 MB in Chromium.

### Battery
- **On battery: use a lower quality preset**: on a 4K display, against Ultra at 60 fps, the battery Medium preset at 30 fps cut the GPU time per second by about 70 % on a bloom scene (5.2 → 3.1 ms a frame) and 57 % on a 37-layer particle scene (8.7 → 7.4 ms a frame); from the default Medium settings the Low preset cut it by about 66 %. It switches live, without reloading the wallpaper.

### Video
- **Video loading: In memory**: AVFoundation reads a looping video past the file cache, so a 137 MB 4K video with a 27.6 s loop read 143 MB per loop (about 5 MB/s). In memory reads it once, for about the file's size in memory (215 MB against 18 MB).
- HDR video on the Metal path decodes to half floats only for PQ or HLG videos under Ultra (Display HDR); SDR videos keep the 8-bit path at the same cost.

### Workshop
- **One SteamCMD session** stayed logged in between downloads: three small items took about 13 s before and 6 s after. (Historical: SteamCMD was replaced by the built-in Steam helper in 1.0.0-beta.13.)

### Screen saver
- Nothing is recorded any more; the screen saver draws live. A scene the desktop already runs is lent to it, so nothing loads again. Scenes a session loaded itself stay loaded, paused, for 120 s: a session in that time resumes them instead of loading again, which took about 2.4 s for a large scene, at the cost of the scene's memory meanwhile.
- A video is decoded once when the desktop already plays it, and each frame is drawn once at the video's own rate, never larger than the placed video.

### Caches
- Caches unused for 60 days are deleted in the background; **Settings › Performance › Caches** shows their size and clears them. macOS's GPU shader cache for the app is cleared at launch when shaders changed or its database is full, so it no longer stops recording ("MDB_MAP_FULL").

### Shadows
- A frame that would redraw exactly what the shadow atlas holds keeps it; a caster draws only into the views that hold it; casters are prepared once a frame.

### UI
- Switching to Installed no longer rescans the library a dozen times; GIF animations pause while the app is inactive.
- Per-frame settings apply without rebuilding the content.

## Measuring

| Tool | Use |
|---|---|
| `SceneFrameBenchmarkTests` (`OWE_SCENE_BENCH`, `OWE_SCENE_BENCH_PASSES`) | Frame GPU/CPU time per scene and per effect pass |
| `SceneDetailEquivalenceTests` | Match Display vs Full, cost and image difference |
| `ParticleLibraryBenchmarkTests`, `LightingFrameBenchmarkTests`, `SceneTextureLoadBenchmarkTests`, `SceneSharedInstanceBenchmarkTests` | Area benchmarks |
| **Show Stats** (Wallpaper Editor toolbar), Scene Edit / Export's readout | WE's per-frame stats over the canvas: GPU time, texture memory, draw calls, effects, particles, script time and more. The renderer counts only while a readout is on screen. |
| `ShaderComparisonSuiteTests` (`Scripts/shader-compare.sh`) | Translator output and rendered frames of two builds compared |
| `OWESignpost` | Signposts are always emitted and cost nothing unless Instruments is recording |
| Log Level **Verbose** | Turns on per-frame metrics (`OWEFrameMetrics`) |

User guide: [Settings › Performance](Settings-Performance)

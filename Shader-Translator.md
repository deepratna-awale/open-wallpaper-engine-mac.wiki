# Shader translator

Wallpaper Engine ships its effects and materials as GLSL written in its own dialect, which it compiles as HLSL. Open Wallpaper Engine translates them to Metal in a **compile helper process**: every shader (effects, image and model materials, puppets, particles) takes one path, `ShaderVariantTranslator.variant`: the HLSL front end, then GLSL → SPIR-V (glslang) → MSL (SPIRV-Cross), then Metal compiles the MSL. This page covers the pipeline, variants and combos, the caches, and when to bump `ShaderVariantTranslator.revision`.

## The toolchain

- glslang and SPIRV-Cross are vendored as source in `Vendor/ShaderToolchain` and built into the app as a local Swift package. Nothing needs installing.
- `InProcessShaderCompiler` wraps them. glslang's global state isn't thread-safe, so calls are serialized inside the library.
- The app runs it in a long-lived helper process (`HelperShaderCompiler`, the app's own executable with `--shader-compile-helper`), so a crash or hang in glslang or SPIRV-Cross costs the helper, not the app. A request whose helper dies is retried once on a new one. Tests translate in process.
- `Scripts/check-toolchain-symbols.sh` (run by CI) checks the two static libraries for symbol clashes.
- The old command-line fallback compiler was removed.

## From WE shader to Metal

| Step | Component | What happens |
|---|---|---|
| 1. Find the source | `ShaderSource` | Roots are searched in order, so a wallpaper's own copy of a shader wins over the WE assets. Includes are inlined; `// [COMBO] {…}` declarations and uniform annotations (`// {"material":…}`) are parsed. |
| 2. HLSL front end | `ShaderPrelude`, `GLSLReservedWords`, `HLSLFrontEnd` (`Scene/Shaders/FrontEnd`) | WE writes GLSL syntax with HLSL's intrinsics (`mul`, `frac`, `saturate`, `float3`, `CAST3`…) and compiles it as HLSL (FXC). The prelude maps the names with preprocessor macros and helpers (including WE's `DECLARE_SAMPLER2D_PARAMETER` and `MAKE_SAMPLER2D_ARGUMENT`), and spells GLSL reserved words a shader uses as names (`common`, `input`, `sample`…) `we_<word>` for glslang's scanner. glslang preprocesses each stage. |
| 3. Typed passes, on tokens | `GLSLTokenizer`, `HLSLConversionPass`, `HLSLLinkage` | On the preprocessed text, by tokens, never by regular expressions on lines. `HLSLConversionPass` applies HLSL's rules where GLSL has none: assignments, returns and arguments convert to their target (a scalar spreads, a wider vector is cut down), operands of different sizes use the narrower, numbers count as true when not zero, `%` on floats, float array indices, `mul` (a vector times a vector is a dot product) and component-wise vector comparisons. `HLSLLinkage` then gives the pair its interface: varyings located by name in both stages, written inputs and attributes copied into globals, resized and missing varyings, fixed attribute locations, `g_TextureN` at texture/sampler N, and the fragment stage's copies of stage-local uniforms. |
| 4. Engine-generated code | `LightingV1Require`, `SceneEngineCombos` | `#require LightingV1` is generated per combo set, as WE generates it; the engine sets `LIGHTS_*`, shadow, cookie, fog, `HDR` and similar combos from the scene and the user's settings. |
| 5. Geometry stages | `GeometryShaderEmulation`, `ParticleQuadExpansion` | Metal has no geometry shaders: WE's `.geom` stages are folded into the vertex stage and drawn instanced (particles, ropes). |
| 6. Translate | `InProcessShaderCompiler` | Both stages together: glslang links them under its relaxed Vulkan rules, which gather the loose uniforms into one std140 block `WEUniforms` at buffer 0, then SPIR-V → SPIRV-Cross → MSL, with reflection (attributes, uniform offsets, textures). In the SPIR-V the reserved words get WE's names back (`restoreReservedNames`), so the reflection carries WE's names without a lookup table. Names MSL can't take (`half`, `this`, a shader's own `log10`…) are renamed for the MSL only. |
| 7. Build pipelines | Renderer, `EffectPipelineArchive` | MSL compiled by Metal; pipeline states recorded into a binary archive |

The old text pass that paired the stages by matching lines (`ShaderPairRewriter`) is gone: its rules live in the front end and work on tokens, for every kind of shader.

## Variants and combos

A WE shader is a family: each `[COMBO]` is a preprocessor switch (`MASK`, `BLENDMODE`, `LIGHTING`…). A **variant** is one (vertex, fragment, combo values) combination.

- Variants are compiled **lazily**, the first time a scene needs one. Scenes use a few hundred of the hundreds of thousands possible.
- Combos come from the material, the effect's pass, user properties and the engine (`SceneEngineCombos`); defaults come from the shader's own declarations.
- As in WE, a sampler's combo (such as `NORMALMAP`) stays undefined while no texture is bound, and `TEX<n>FORMAT` is set for every texture a `formatcombo` sampler gets, its default included.
- A variant is keyed only on the combos its shaders actually name, so unrelated combos don't multiply the cache.

## Caches

| Cache | Where | Keyed on |
|---|---|---|
| **Variant cache** | `~/Library/Caches/app.openwallpaperengine/shader-variants/<generation>` | The inputs, `ShaderVariantTranslator.revision` and the toolchain fingerprint (compiler, versions, options) |
| **In-memory** | Per translator | Same key |
| **Pipeline binary archive** | `EffectPipelineArchive`, in the caches directory | GPU (name and registry ID), OS build, `ShaderVariantTranslator.revision` and the toolchain, and its own `revision` (not the app version, so an update keeps it) |

- A **generation** directory holds everything one revision and compiler can produce. A change starts a new directory; other generations unused for a while are deleted (`pruneStaleGenerations`), so two builds used side by side each keep theirs.
- The **binary archive** lets a later launch skip the GPU backend compile of every pipeline it has seen. A file Metal refuses is replaced; writes go to a staging file renamed into place; every write serializes a fresh archive; writes are debounced to the end of a compile burst; a failed write isn't retried in the same session (a Metal bug makes retries crash).
- **Settings › Diagnostics** shows the compiler's versions and the number of translated variants.
- **macOS's GPU shader cache** for the app (`Core/Caches/MetalShaderCache`) is cleared at launch when the translator or archive revision changed or its usage database is full, but only while no other copy of the app uses it. An isolated copy keeps its own.

## Crash and hang protection

- Every compile runs on one dedicated `ShaderCompileThread` under a **watchdog**. glslang can't be interrupted, so a compile that overruns abandons the thread; later compiles that session fail fast.
- `InProcessCompileCrashGuard` records the shader being compiled. If the compiler crashes or hangs on it, that shader is **quarantined**: later compiles skip it and compile every other one.
- A source the compiler rejects is written to `~/Library/Caches/app.openwallpaperengine/FailedShaders` (a folder only the user can read), one file per shader and stage, so the compiler's line numbers can be read against it.
- Failures are logged once in the `ShaderTranslator` category; no `try?` hides them.

## `ShaderVariantTranslator.revision`

> [!IMPORTANT]
> **Bump `ShaderVariantTranslator.revision`** (in `Scene/Shaders/ShaderVariant.swift`) whenever translated output for the same input can change: prelude, front end, conversions, linkage, generated code. `ShaderVariantCacheTests` fails when the output changes without a bump. Bump `EffectPipelineArchive.revision` when what goes into the archive changes (e.g. descriptor fields).

This is the project's rule 6, "Caches are versioned": see [Contributing](Contributing).

## The Shader Editor

The Wallpaper Editor's [Shader Editor](Shader-Editor) checks an edited pair with the same translator (`EditorShaderChecker`: `ShaderVariantTranslator.variant`, then on failure the steps one by one to find the failing step's text). Each error's line is mapped back to the edited file through the prelude, the inlined includes and the front end's edits (`ShaderLineMap`).

## Comparing two translator builds

`Scripts/shader-compare.sh <run> [--baseline <run>]` runs `ShaderComparisonSuiteTests` with `OWE_ASSETS`: it translates every shader pair it can reach (and a library's, with `--library`) with several combo sets, records ok or failed and a hash of each output, and draws a list of scenes (`--scenes`), comparing the frames with a baseline run by mean difference and SSIM, never byte equality. See [Environment variables](Environment-Variables).

## HLSL and limits

- WE's Direct3D-only HLSL sources are not used; the GLSL sources are.
- All loose uniforms of a pair share one buffer (`WEUniforms`, buffer 0) rather than taking a buffer slot each.

User guide: [Settings › Plugins, Permissions, Diagnostics, About](Settings-Plugins-Permissions-Diagnostics-About)

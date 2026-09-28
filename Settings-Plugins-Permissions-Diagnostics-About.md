# Settings › Plugins, Permissions, Diagnostics and About

The last four Settings tabs: a plugin toggle, the audio permission, diagnostic information, and the About page.

## Plugins

| Section | Contents |
|---|---|
| **Internal** | **Animates**: animates GIF thumbnails in the wallpaper grid. **Description…** shows a preview. "This may affect performance." |
| **Third-party** | None yet |

These settings take effect without saving.

## Permissions

| Permission | Why |
|---|---|
| **Screen & System Audio Recording** | Needed for audio visualizers, audio-reactive scenes and SceneScript, video music sync, and web wallpapers' audio. macOS exposes system audio capture through the Screen Recording permission. |

- The row shows **Allowed** (green) or **Required** (orange).
- **Grant Access** asks macOS once (disabled once granted). **Open Privacy Settings** opens the right pane of System Settings. **Recheck** reads the state again.
- Audio capture starts on its own once the permission is granted; no restart is needed.
- Without it, audio-reactive wallpapers receive silence.

At launch, OWE may show an alert offering **Grant Access**, **Open Permissions Page**, **Later** or **Don't Ask Again**.

> [!NOTE]
> OWE never asks macOS on its own in the background; the system prompt appears only when you click Grant Access.

## Diagnostics

| Section | Shows |
|---|---|
| **Assets** | The path of the Wallpaper Engine assets in use, or "No assets available" |
| **Shader Compiler** | The built-in compiler (glslang and SPIRV-Cross versions). Shaders are translated from GLSL to Metal by this compiler, once, and cached. |
| **Shader Cache** | **Translated variants**: how many shader variants are cached. **Refresh** recounts. WE shaders are translated per combination of options the first time a scene uses them, then reused. |

Values can be selected and copied, which is useful in bug reports.

## About

The About page (also **Open Wallpaper Engine › About Open Wallpaper Engine**) shows the app icon, name, version, and the contributors with their GitHub links: Haren Chen (original creator), MrWindDog (upstream maintainer), Chen Chia Yang (scene rendering, Workshop, multi-display), Deepratna Awale, 1ris_W (Chinese i18n) and Klaus Zhu (original logo design). See [[Legal and credits|Legal-and-Credits]].

Read more (for developers): [[Audio system|Audio-System]] and [[Shader translator|Shader-Translator]]

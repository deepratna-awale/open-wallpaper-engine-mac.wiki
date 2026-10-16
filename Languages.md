# Languages

Open Wallpaper Engine's interface is available in **English and 15 other languages**. This page lists them and explains how to switch.

## Supported languages

| Language | Code |
|---|---|
| English | `en` |
| German (Deutsch) | `de` |
| French (Français) | `fr` |
| Spanish (Español) | `es` |
| Brazilian Portuguese (Português do Brasil) | `pt-BR` |
| Italian (Italiano) | `it` |
| Japanese (日本語) | `ja` |
| Korean (한국어) | `ko` |
| Simplified Chinese (简体中文) | `zh-Hans` |
| Traditional Chinese (繁體中文) | `zh-Hant` |
| Russian (Русский) | `ru` |
| Polish (Polski) | `pl` |
| Turkish (Türkçe) | `tr` |
| Ukrainian (Українська) | `uk` |
| Arabic (العربية) | `ar` |
| Hindi (हिन्दी) | `hi` |

The project's README is also translated into each of these languages.

## Switching the language

1. Open **Settings › General › Basic Setup › Language**.
2. Choose **Follow System** (the default) or a language, shown in its own name.
3. Click **OK** and **reopen** OWE (or click **Restart Now**). A new language takes effect the next time the app opens. The setup assistant's Welcome step offers the same choice.

You can also set the app's language in **System Settings › General › Language & Region › Applications**; the setting is the same one.

## What is translated

- The whole interface: menus, settings, sheets, alerts, help text.
- **Wallpaper Engine's own labels** (effect and property names from WE) use WE's translations from its UI strings, which come with the [assets](Wallpaper-Engine-Assets), in your language over English.
- Values that are stored or sent to Steam (tags, types, ratings) stay in English internally but are shown translated.
- **A wallpaper's own translations.** Property titles, text rows and combo choices that an author wrote as `ui_` keys, with their own translation tables in `project.json` (`general.localization`), show in the app's language, as Wallpaper Engine resolves them: Wallpaper Engine's own translation of a key first, then the author's text in your language, then the author's English, then the key. They show in Details, Scene Edit / Export and the Wallpaper Editor's property choices, without the markup authors put in titles.
- Everything else a wallpaper shows (its title, description, and property names written as plain text) is whatever the author wrote.

Read more (for developers): [UI, localization and settings storage](UI-Localization-and-Settings-Storage)

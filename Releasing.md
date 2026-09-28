# Releasing

A summary of [`docs/releasing.md`](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/deepratna/feature-work/docs/releasing.md). `.github/workflows/release.yml` builds the app, signs it with **Developer ID** under the **hardened runtime**, **notarizes** and **staples** it, and attaches a zip, a DMG and SHA-256 sums to a **draft** GitHub release. Downloads open on any Mac without a Gatekeeper warning.

## One-time setup: repository secrets

Add these under *Settings → Secrets and variables → Actions*. The workflow's first step fails with a list of whatever is missing.

| Secret | What it is |
|---|---|
| `BUILD_CERTIFICATE_BASE64` | The *Developer ID Application* certificate and private key, `.p12`, base64 |
| `P12_PASSWORD` | The `.p12` export password |
| `KEYCHAIN_PASSWORD` | Any random string; locks the runner's throwaway keychain |
| `DEVELOPMENT_TEAM` | The 10-character Team ID |
| `ASC_KEY_ID` | App Store Connect API key ID |
| `ASC_ISSUER_ID` | App Store Connect issuer ID (UUID) |
| `ASC_KEY_P8_BASE64` | The key's `AuthKey_<ID>.p8`, base64 |
| `USER_PAT` | A GitHub token with `contents: write`, to publish the release |

Fallback for the three `ASC_*` secrets: `APPLE_ID` and `APPLE_APP_PASSWORD` (an app-specific password). The API key is preferred, since it doesn't depend on a person's Apple ID or 2FA.

### The Developer ID certificate

Needs a paid Apple Developer Program membership; only the Account Holder can create one, and an *Apple Development* certificate is not enough.

1. Xcode → Settings → Accounts → the team → *Manage Certificates…* → **+** → *Developer ID Application* (or create it on developer.apple.com with a CSR).
2. Keychain Access → *My Certificates* → export "Developer ID Application: …" as `.p12` with a password (from *My Certificates*, so the private key is included).
3. `base64 -i DeveloperID.p12 | pbcopy` → `BUILD_CERTIFICATE_BASE64`; the password → `P12_PASSWORD`. Delete the `.p12` afterwards.

Check locally with `security find-identity -v -p codesigning`.

### The App Store Connect API key

1. appstoreconnect.apple.com → Users and Access → *Integrations* → *App Store Connect API* → *Team Keys* → **+**, access **Developer**.
2. Download `AuthKey_<KEYID>.p8` (only once); note the Key ID and Issuer ID.
3. Base64 the `.p8` into `ASC_KEY_P8_BASE64`; set `ASC_KEY_ID` and `ASC_ISSUER_ID`.

## Cutting a release

The version comes from the tag: `vX.Y.Z` → `CFBundleShortVersionString` X.Y.Z; `CFBundleVersion` is the workflow run number.

```sh
git tag v0.9.0
git push origin v0.9.0
```

Or *Actions → Release → Run workflow* with an **existing** tag.

The run:

1. Check the secrets.
2. Import the certificate into a temporary keychain.
3. Archive with manual signing, hardened runtime, `--timestamp`, no `get-task-allow`; export (`developer-id`).
4. Verify every Mach-O is Developer ID + runtime + timestamp.
5. Notarize the app (`notarytool submit --wait`; on failure it prints `notarytool log`) and staple.
6. Zip; build the DMG (signed, notarized, stapled).
7. Verify with `codesign`, `spctl` and `stapler validate`.
8. Create a **draft** release. The keychain and key file are deleted in an `always()` step.

Review the draft on GitHub, edit the notes, then *Publish*. The website's download button picks up the newest release automatically.

## Verifying a download

```sh
shasum -a 256 -c OpenWallpaperEngine-0.9.0.sha256
ditto -x -k OpenWallpaperEngine-0.9.0.zip /tmp/owe-check
APP="/tmp/owe-check/Open Wallpaper Engine.app"
codesign --verify --deep --strict --verbose=2 "$APP"
spctl -a -t exec -vv "$APP"        # accepted, source=Notarized Developer ID
xcrun stapler validate "$APP"
spctl -a -t open --context context:primary-signature -vv OpenWallpaperEngine-0.9.0.dmg
xcrun stapler validate OpenWallpaperEngine-0.9.0.dmg
```

## Entitlements

Not sandboxed; `cs.allow-jit` (JavaScriptCore), network client, user-selected files, Downloads read-only. Metal, WebKit, ScreenCaptureKit audio (a privacy prompt) and running `/usr/bin/perl` with the bundled `nowPlayingAdapter.pl` (a resource) need nothing more under the hardened runtime. The app links only system frameworks, so no nested code needs signing; the verify step fails if that changes.

User guide: [Installing](Installing)

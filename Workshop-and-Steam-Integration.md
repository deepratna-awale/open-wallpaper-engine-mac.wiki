# Workshop and Steam integration

How Open Wallpaper Engine talks to Steam: one Steam login through the bundled `owe-steam-helper`, item installation and dependencies. Code lives in `Workshop/`, `Library/` and `SteamHelper/`.

> [!NOTE]
> SteamCMD and the Steam Web API key are gone (deprecated in 1.0.0-beta.13). Don't reintroduce either as a fallback: one Steam login (QR code in the Steam mobile app, or password and Steam Guard code) does everything.

## Channels

| Channel | Used for | Components |
|---|---|---|
| **`owe-steam-helper serve`** (subprocess, JSON lines on stdin/stdout) | Sign-in (QR or credentials), Workshop queries over the client protocol (`PublishedFile.QueryFiles`, `GetUserFiles`, `GetDetails`), subscribe/unsubscribe, favourites, votes, comments, the licence check (`ownsApp`), subscription notices as events | `SteamHelperClient`, `SteamHelperTransport`, `SteamAccount`, `WorkshopAPIService` |
| **`owe-steam-helper download`** (one subprocess per download, DepotDownloader's code) | Workshop downloads (`-app 431960 -pubfile <id>`) and the WE assets (depots 431961 and 431966 with a file list) | `SteamHelperDownload`, `WorkshopDownloadService` |
| **Public Steam endpoints** (HTTPS, no key) | Item details (`ISteamRemoteStorage/GetPublishedFileDetails`), author names and avatars (the public community profile XML) | `WorkshopAPIService`, `SteamProfileXMLParser` |

The helper is a .NET 9 program (`SteamHelper/`, SteamKit2 plus `Vendor/DepotDownloader`), shipped one file per architecture in `Contents/Helpers` (`owe-steam-helper-arm64`, `-x86_64`) and found by `SteamHelperLocator` (`OWE_STEAM_HELPER` overrides). Its protocol is in [`SteamHelper/README.md`](https://github.com/deepratna-awale/open-wallpaper-engine-mac/blob/main/SteamHelper/README.md). It logs on with the refresh token and never uses an access token: the Web API refuses `GetUserFiles` with a QR sign-in's access token and won't renew it.

## Credentials (`Core/Keychain`, `SteamCredentials`, `SteamLogin`)

- The login (account name, SteamID and Steam's **refresh token**, about 200 days) lives in the Keychain. It reaches the helper only on **stdin**; the helper keeps it in memory and never writes it to disk.
- The **password and Steam Guard code** go to the helper once and are never stored or logged (`SteamSecretRedactor` scrubs logged output).
- An isolated copy (the test host, `OWE_ISOLATED_STATE`) keeps the login in memory (`InMemoryKeychain`) and never calls the keychain, so it can't block on a keychain prompt.
- From two weeks before the token's `exp`, Settings and the Workshop tab show the end date with **Log In Again**. A login Steam refuses mid-session (or during the ownership check) signs out; requests made together after a disconnect share one re-logon.

## The account, as in WE

- Downloading subscribes (`WorkshopSubscriptions`), Unsubscribe unsubscribes from items the app downloaded, the heart adds or removes a favourite, Rate Up / Rate Down vote. Required items downloaded as dependencies aren't subscribed. Without the login, or when Steam refuses, the action still happens locally and the failure is logged.
- Subscription notices from Steam (`SteamSubscriptionDownloads`) download a new subscription straight away; an unsubscribe elsewhere keeps the installed copy. Favourites send no notice, so `SteamFavoritesSync` reads the list at login, when the app comes forward (at most every 2 minutes) and every 30 minutes.
- `WorkshopUpdateChecker` asks Steam at login and every 6 hours which installed items changed since they were downloaded, and downloads the newer version into a copy of the installed folder, so DepotDownloader fetches only the changed chunks. A display showing the item reloads it.
- `WorkshopComments` reads an item's comments, 20 at a time, only when the Comments section is opened.

## Downloads

- Queued, retryable, and shown in the Downloads tab (`DownloadsView`), grouped into In Progress, Queued, Failed and Completed, with progress, speed and time left from DepotDownloader's output, and Steam's message on a failed row. `SteamHelperDownloading` is a protocol, so tests use a fake; the DepotDownloader lines the app reads are pinned by tests.

## Filters and search (`WorkshopFilter`)

- Show Only, Rating, Type and Resolution are OR within a group; groups AND together; a group with nothing or everything checked doesn't filter.
- Rating, Type and Resolution are exclusive categories, so the unchecked tags become `excludedtags`, as WE's own browser sends them.
- QueryFiles doesn't AND several `requiredtags` reliably, so at most one tag is required with `match_all_tags=true`; further AND-ed tags are checked on the results. OR-ed genres go as `requiredtags` with `match_all_tags=false`.
- Results checked locally are paged by `WorkshopViewModel`, which counts pages over what passes. Only the newest search shows its results.
- **Sorts** are WE's own list, in WE's order (`WorkshopSortOrder`): Top Rated (RankedByVote), Most Popular (Year), (Month), (Week) and (Today) (RankedByTrend with `days` 365, 30, 7 and 1), Most Recent, Most Up Votes and Most Subscriptions. The tab starts on Most Popular (Year), as WE does. Text search uses the text-search ranking. WE's account lists (My Favorites, Friends' Favorites…) aren't offered.
- **Exact phrase** (`WorkshopSearchText`): once the search has two words, WE's checkbox sends it quoted; a search the user quotes is sent as typed.
- **Hide Anime** (the filter sidebar's Filter Settings, saved, kept by Reset Filters) leaves out the Anime, MMD, Girls, Guys and Music genres unless one is ticked (`WorkshopTags.hiddenByHideAnime`).
- **Installed sorts** (the library, not Steam) add WE's Favorite and Last Updated: the most recently updated Workshop items first, by Steam's `time_updated` when the app has read it, else by when the item's folder last changed.

## Installing items (`WorkshopItemInstaller`)

- A download's install dir is a hidden `.owe-download` folder **inside the storage folder**. The finished item is **renamed** into `<storage>/<id>` and the staging folder deleted, so the library never sees half an item.
- An item the storage folder already has is kept; no second copy stays behind.
- A preview the user applies moves from the size-capped preview cache into storage the same way.
- A storage folder on a disconnected volume fails the download with that reason; nothing falls back elsewhere.
- `DownloadedWallpaperIndex` records downloaded IDs, dates and stored Workshop tags.

## Dependencies

| Component | Role |
|---|---|
| `WorkshopDependencyResolver` | Finds referenced items: `project.json`'s `dependency` (one ID or a list) and references in loose files (`materials/workshop/<id>`, JSON contents). Links each installed dependency's folders into the wallpaper (`effects/workshop/<id>` → `<item>/effects`). |
| `WorkshopDependencyService` | Scans an item once per session and fetches what isn't installed; reports per-dependency status for the Details banner |
| `WorkshopDependencyIndex` | A hidden file in the library marking dependency-only items |
| `InstalledLibrary` | Lists what WE lists; hides asset items and dependency-only items |
| `WorkshopDependencyCleanup` | After a delete, removes dependency-only items nothing left references (logged) |
| `WorkshopAssetResolver` | Finds files in dependencies at load time |

## Installed tags (`InstalledWorkshopTagSync`)

For installed items whose `project.json` has at most one tag: read once with GetPublishedFileDetails (in batches, one request at a time, throttled), only with the Steam login; re-read when a later `time_updated` is seen. Offline, stored tags are used.

User guide: [Steam Workshop](Steam-Workshop) and [Steam login](Steam-Login)

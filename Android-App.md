# Android App

The Android app lives in `mobile/`. It is a Tauri 2 shell around a React phone UI. The phone UI reuses the shared
[core](Architecture#the-shared-core) and the desktop renderer's hooks and pages. It runs its own torrent engine, written
in Rust, so no computer is needed.

Every release includes a signed APK for 64-bit ARM phones (see [Releases](#releases)). Plugins, saved albums, sharing, backup, updates and Discord are not
on the phone yet. See [What is not on the phone](#what-is-not-on-the-phone).

## Layout

```
mobile/
  ui/                       The phone's page (React), built by Vite to mobile/dist
    main.tsx                Startup: theme, platform, phone API, render
    MobileApp.tsx           The phone shell: top bar, page, mini player, tabs, Now Playing
    components/             MobileTopBar, TabBar, MiniPlayer, NowPlaying, LibraryPage
    api.ts                  The phone's window.chomusuke: core plus stubs
    platform.ts             installPlatform for Tauri: files, fetch, logger, secret box
    torrents.ts             PhoneTorrents: the core's TorrentSource over the Rust engine
    native-audio.ts         NativeAudio: an <audio>-shaped front for the Android player
    native-audio-tauri.ts   Binds NativeAudio to the player plugin
    secret-box.ts           AES-GCM secret box
    mobile.css              Phone layout styles
    index.html              The page and its Content Security Policy
  vite.config.ts            Builds mobile/ui into mobile/dist
  src-tauri/
    src/                    engine.rs, stream.rs, range.rs, fixture.rs, lib.rs
    capabilities/           default.json: what the page may call
    permissions/            Generated allow/deny files for the app's commands
    gen/android/            The Android project, including the Kotlin plugins
    tauri.conf.json, build.rs, Cargo.toml
```

## How it fits together

```mermaid
flowchart LR
  subgraph Page["Page (Android WebView)"]
    App["MobileApp + shared hooks and pages"]
    Api["Phone API (mobile/ui/api.ts)"]
    Core["src/core"]
    Audio["NativeAudio"]
  end
  subgraph Rust["Rust (Tauri)"]
    Engine["rqbit engine"]
    Stream["Stream server (127.0.0.1)"]
  end
  subgraph Kotlin["Kotlin (Android)"]
    Player["PlayerPlugin and PlaybackService (Media3)"]
    Secrets["SecretsPlugin (Keystore)"]
  end
  App --> Api
  Api --> Core
  Api -- "torrent_add, torrent_stats" --> Engine
  App --> Audio
  Audio -- "plugin:player|..." --> Player
  Api -- "plugin:secrets|data_key" --> Secrets
  Engine --> Stream
  Player -- "HTTP Range requests" --> Stream
  Engine <--> Swarm["BitTorrent peers"]
  Core -- "fetch (Tauri http plugin)" --> Web["Search sites, indexers, chart APIs"]
```

What happens when you press play:

```mermaid
sequenceDiagram
  participant P as Page (React + core)
  participant E as Rust engine
  participant S as Stream server
  participant K as Kotlin player
  P->>P: core search, open result (opaque id, as on desktop)
  P->>E: torrent_add (magnet or .torrent bytes)
  E-->>P: info hash, name, piece length, file list, magnet
  P->>P: albumFromTorrent builds the album (track.url points at the stream server)
  P->>K: plugin:player|set_queue (track.url)
  K->>S: GET track.url (Range: bytes=0-)
  S->>E: read the file (pieces fetched on demand)
  S-->>K: 206 audio bytes, playback starts
  K-->>P: state events (position, buffering, ended)
```

## Startup (`mobile/ui/main.tsx`)

1. `applyTheme(loadAppearance(), loadBackgroundImage())`, the same theme code as the desktop renderer.
2. `installTauriPlatform()` installs files, `fetch` and logging into core, creates `<app data>/core/`, and asks the
   Kotlin plugin for the data key to build the secret box.
3. `createPhoneApi()` loads the stores and returns the API, which is set as `window.chomusuke`.
4. `<MobileApp/>` renders inside the shared `ErrorBoundary`.

If any step fails, the page shows "Chomusuke couldn't start" with the error. There is no `captureErrors()`: on the phone
the console is the log (logcat).

## Reuse of core and the renderer

- **Core.** `createPhoneApi` calls `createCoreApi` with the same stores and registry classes as the desktop. Only the
  platform parts differ: see the tables in [Architecture](Architecture#the-shared-core).
- **Shell wiring.** `src/renderer/src/useShell.ts` creates the player, queue, radio, navigation, album loader and
  searches, and the actions the pages call. The desktop `App.tsx` and the phone `MobileApp.tsx` both call it and only
  lay the result out. `useShell(setToast, createAudio?)` takes an optional audio factory; the phone passes
  `createNativeAudio`.
- **Pages.** `PageContent` renders Home, Explore, search results, albums, Liked, Playlist and Saved albums on both apps.
  The phone adds a `library` page kind (`navigation.ts`), which the phone shell draws itself with `LibraryPage`.
- **Styles.** `src/renderer/src/global-styles.ts` (fonts and the cascade layers) is imported by both entries. Phone
  layout rules are in `mobile/ui/mobile.css`.
- **Audio.** `usePlayer` drives an `AudioOutput`, the subset of `HTMLAudioElement` it uses, plus an optional
  `describe(meta)`. On the desktop that is an `Audio` element. On the phone it is a `NativeAudio`. The player also skips
  the Media Session API when the WebView has none.

## The phone UI

| Part | What it does |
|---|---|
| Bottom tabs (`TabBar`) | Home, Explore and Library. Pages opened from a tab (an album, search results) keep that tab lit |
| Top bar (`MobileTopBar`) | The page title, a search button that opens the field in its place, a back arrow on inner pages, and a settings gear on the Library tab. The field takes a search, or a magnet link, info hash or torrent URL, like the desktop box |
| Library tab (`LibraryPage`) | Links to Liked songs and Saved albums, and the list of playlists |
| Mini player (`MiniPlayer`) | Shows the playing track above the tabs. Tapping it opens Now Playing |
| Now Playing (`NowPlaying`) | Full screen: cover or lyrics, seek bar, previous, play and next, rating buttons and add to playlist |

The Android back button closes Now Playing first, then goes back a page. A back listener replaces the system's handling,
so it is only registered while there is something to go back to. Otherwise back leaves the app as usual.

## The phone API (`mobile/ui/api.ts`)

`createPhoneApi` returns `{ ...core, platform: 'android', ...stubs }`.

| Real, from core | Notes |
|---|---|
| Open a source, open a saved song, search, open a result, browse | Providers are Internet Archive and any Torznab indexers |
| Ratings, playlists, play history, Home shelves, similar songs and radio | Files `ratings.json`, `playlists.json`, `history.json` under the app data folder |
| Lyrics | LRCLIB, as on the desktop |
| Provider list, Torznab save and test, enable, remove, reorder | API keys go through the secret box |
| Torrent stats | Polled from Rust every 2 seconds (`torrent_stats`) |

### What is not on the phone

| Missing | What the stub does |
|---|---|
| Plugins (install, options, test, bot check) | Answer "Not available on the phone yet." `buildProviders` gets no plugin runtime, so plugin sources are left out, and so are the chart sources they provide |
| Stream plugins (`httpSource`) | Not supplied to core. Plugin sources are not built on the phone anyway |
| Saved albums, keeping and seeding, sharing settings | Return an empty library. Keep answers "not available". The engine never uploads |
| Open a local `.torrent` file, save the `.torrent`, copy the magnet, torrent details | "Not available", `false` or `null` |
| Backup export and import | "Not available" |
| Updates | State `off`; the other calls do nothing |
| Discord status | `off` |
| Window controls, window appearance | Do nothing |

Nothing is kept between launches except settings, ratings, playlists and history.

## The torrent engine (`mobile/src-tauri/src/engine.rs`)

One rqbit session (`librqbit`, built with rustls and `disable-upload`). Tauri commands, each allowed in
`capabilities/default.json`:

| Command | Does |
|---|---|
| `torrent_add` | Adds a magnet or `.torrent` bytes and returns `{ infoHash, name, pieceLength, files, magnet }` |
| `torrent_remove` | Deletes a torrent and its files. The page calls it when it cannot build an album from what it added |
| `torrent_stats` | Peers, speeds and bytes uploaded per torrent |
| `media_base` | The stream server's base URL, `http://127.0.0.1:<port>/media/<token>` |
| `fixture_magnet` | Only in `fixture` builds |

Behaviour:

- **Fresh each launch.** The session folder (`<app cache>/torrents`) is emptied at start. Nothing is kept between launches.
- **Nothing downloads up front.** A torrent is first added list-only to learn its info hash, then added with no files
  selected and a sub-folder named after the info hash. rqbit still streams unselected files, fetching only the pieces
  a stream reads.
- **No sharing.** `disable-upload` is on. UPnP port forwarding is off. DHT is on in normal builds, without persistence.
- **Same magnet twice** returns the torrent already added, without waiting for metadata again.
- **90 seconds** for metadata, then the error is `noPeers`.
- **Errors** come back as `{ kind: noPeers | unsafePaths | invalid, detail }`. `PhoneTorrents` turns each into the
  desktop's message ("No peers answered…", "This torrent contains unsafe file paths…", "That isn't a valid torrent.").
  rqbit's own path checks decide `unsafePaths`.
- **Paths.** In multi-file torrents, file paths start with the torrent's name, as on the desktop, so a song gets the
  same key on both.

The page builds the album itself. `PhoneTorrents.load` calls core's `albumFromTorrent` with the engine's metadata, so
the caps (50,000 files, 5,000 tracks, 64 MiB piece length), the check for `..` and absolute paths, and the "no playable
audio" check are the desktop's. The check that every file resolves inside the store folder needs `node:path`, so core
leaves it to the caller: the desktop engine does it, and on the phone rqbit rejects unsafe paths itself.

## The stream server (`stream.rs`, `range.rs`)

An axum server on `127.0.0.1` with a random port, the phone's counterpart of the
[desktop stream server](Torrent-Engine-and-Streaming).

```
http://127.0.0.1:<port>/media/<64-hex token>/<info hash>/<fileIndex>
```

| Rule | Detail |
|---|---|
| Token | 32 random bytes per launch, compared in constant time. A wrong token or an unknown torrent answers 404 |
| Host header | Must be exactly `127.0.0.1:<port>`, otherwise 403 (DNS rebinding) |
| Files | Only extensions in the media table (the same table as `MEDIA_TYPES` in `src/core/torrent-album.ts`), each with a fixed MIME type. Anything else is 404 |
| Range | `range.rs` follows the rules of `src/core/range.ts`: single range, 206 with `Content-Range`, 416 when unsatisfiable, whole file for malformed headers |
| Headers | `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, `Cache-Control: no-store` |
| Seeking | A seek or skip drops the response body, and with it the torrent stream |

## Native playback

`<audio>` is not used on the phone. A Media3 ExoPlayer in a foreground service plays the stream URL, so music continues
with the screen off.

- **`PlaybackService.kt`** is a `MediaSessionService` with `foregroundServiceType="mediaPlayback"`, exported so the
  system, Bluetooth and Android Auto can bind to the session. It builds the ExoPlayer with music audio attributes and
  audio focus, pauses when headphones are unplugged, and holds a network wake lock while playing, because rqbit keeps
  fetching from peers with the screen off. Media3 publishes the session to the lock screen, notification and headset
  controls.
- **`PlayerPlugin.kt`** is the page's remote control. Commands `set_queue`, `play`, `pause` and `seek` go to the service
  through a Media3 controller. Every player change comes back as a `state` event: `playing`, `playWhenReady`,
  `buffering`, `ended`, `position`, `duration`, `buffered`, `index`, `title` and `error` (times in seconds). The
  controller is released with the activity and reconnects on the next command.
- **`native-audio.ts`** (`NativeAudio`) is an `EventTarget` with the `<audio>` members `usePlayer` uses. Setting `src`
  sends a one-track queue and starts it; next and previous are decided by the page, not Media3. Position is only sent on
  changes, so `currentTime` is extrapolated every 250 ms while playing. `paused` follows the request, not the sound,
  as on an `<audio>` element. `volume` is only stored: the phone's volume is the system's.
- **Notification text.** `describe()` passes only the title and artist to Media3. The cover is not sent.

`MainActivity` keeps itself through orientation, display size and font changes (`configChanges` in the manifest).

## Secrets

Torznab API keys use the same `SecretBox` interface as on the desktop (`available`, `encrypt`, `decrypt`).

- `SecretsPlugin.kt` makes a random 32-byte data key, seals it with an AES-GCM key that lives in the Android Keystore
  and cannot be exported, and keeps the sealed copy in app-private preferences. `data_key` returns it to the page. If
  the sealed key exists but the Keystore key is gone, a new data key is made, because the old one is lost anyway.
- `secret-box.ts` encrypts with AES-256-GCM (`@noble/ciphers`) under that key. A ciphertext is
  `base64(nonce | cipher+tag)`.
- Without the plugin (the desktop dev window), `phoneSecretBox` returns a box that refuses to store secrets.

## Permissions and Content Security Policy

| What | Setting |
|---|---|
| Tauri capability (`capabilities/default.json`) | `core:default`, the torrent commands plus `media_base` and `fixture_magnet`, `player:default`, `secrets:default`, the `fs` read, write, rename, copy, mkdir, remove and exists commands scoped to `$APPDATA/core`, and `http:default` for `https://*:*` and `http://*:*` |
| Android manifest | `INTERNET`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `WAKE_LOCK`. `allowBackup` is off |
| Cleartext traffic | Release builds allow plain http only to `127.0.0.1` (`network_security_config.xml`). Debug builds allow it everywhere |
| CSP | Tauri's own CSP is `null`. The policy is the `<meta>` tag in `mobile/ui/index.html`: the desktop renderer's policy, with `connect-src 'self' ipc: http://ipc.localhost` for Tauri's bridge. Media only from `http://127.0.0.1:*`, images from the same short list of cover hosts |

Core's `fetch` calls go through Tauri's `http` plugin. Core follows redirects itself (`redirect: 'manual'`) to check each
hop, so the phone's `fetch` passes `maxRedirections: 0` in that case.

## Offline fixture (`fixture.rs`)

Building with the `fixture` Cargo feature adds a second rqbit session that seeds a generated album, "Chomusuke Fixture",
on `127.0.0.1`: three 20-second WAV sine tones (220, 440 and 880 Hz) and a `notes.txt` that must be neither
downloaded nor served. The pieces are 16 KiB, so seeking really waits for the pieces it needs. The engine has no DHT,
trackers or local discovery in these builds, so nothing leaves the device.

In a fixture build the page also registers no providers, so searches return nothing and nothing reaches archive.org or an
indexer. The page logs `[fixture] magnet: …` to the console; paste that magnet into the search field to play the album.

## Run and build

| Command | What it does |
|---|---|
| `npm run mobile:ui` | Builds the phone page to `mobile/dist` with Vite |
| `npm run mobile:android` | `tauri android dev --features fixture`: runs on a connected device or emulator with the offline fixture album |
| `npm run mobile:dev` | `tauri dev --features fixture`: opens the shell in a desktop window (480x720). The player and secrets plugins are registered on Android only, so audio does not play there |
| `npx tauri android build --apk --debug` | A standalone debug APK. It has no `fixture` feature, so it uses the real network and does not need the computer |

`tauri.conf.json` runs `npm run mobile:ui` before `tauri dev` and before `tauri build`, so each run starts from a freshly
built page. There is no dev server or hot reload.

## Releases

The `android` job in `.github/workflows/release.yml` builds the release APK alongside the desktop installers (see
[Build, Test and Release](Build-Test-and-Release#ci-and-releases-githubworkflowsreleaseyml)):

- **One ABI.** `--target aarch64` builds for 64-bit ARM only, which covers current phones and keeps the APK small.
- **Version.** `--config '{"version":"X.Y.Z"}'` sets `versionName` to the release version, and Tauri derives
  `versionCode` from it (major × 1,000,000 + minor × 1,000 + patch), so each release installs over the last one.
- **Signing.** `app/build.gradle.kts` signs release builds when `ANDROID_KEYSTORE_PATH`, `ANDROID_KEYSTORE_PASSWORD`
  and `ANDROID_KEY_ALIAS` are set. Without them, `tauri android build` makes an unsigned APK as before. The workflow
  writes the keystore from the `ANDROID_KEYSTORE_BASE64` secret and uses the alias `chomusuke`.
- **The file** is `Chomusuke-<version>-android-arm64.apk` on the GitHub release.

### The signing keystore

Android only installs an update signed with the same key as the installed app. Make the keystore once, keep a backup
outside the repository, and never replace it: with a new key, everyone would have to uninstall first (and lose their
ratings and playlists).

```powershell
keytool -genkeypair -v -keystore chomusuke-release.jks -alias chomusuke -keyalg RSA -keysize 4096 -validity 10000 -storetype PKCS12
[Convert]::ToBase64String([IO.File]::ReadAllBytes("chomusuke-release.jks")) | Set-Clipboard
```

Then add two repository secrets (Settings → Secrets and variables → Actions): `ANDROID_KEYSTORE_BASE64` (the
clipboard) and `ANDROID_KEYSTORE_PASSWORD` (the password `keytool` asked for). A PKCS12 keystore uses the same password
for the key. Without the secrets, the `android` job fails, and with it the release.

## Tests

- `npm test` includes `mobile/ui/**/*.test.ts`: `native-audio.test.ts`, `secret-box.test.ts` and `torrents.test.ts`.
- `cargo test` in `mobile/src-tauri` runs the Rust unit tests (range parsing, media types, add errors, token
  comparison). `cargo test --features fixture` adds the engine tests, which stream the fixture album end to end,
  including ranges, "only what is streamed is downloaded", removal and bad torrents.
- CI runs neither the Rust tests nor `check:core`.

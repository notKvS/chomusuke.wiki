# Architecture

Chomusuke is a TypeScript app with two shells: an Electron desktop app and an Android app built on Tauri 2. The audio
never goes through a server of ours: each app joins torrent swarms itself, and plays the pieces it receives through a
small HTTP server that only listens on the local machine.

## Overview

```mermaid
flowchart TB
  subgraph Desktop["Desktop app (Electron)"]
    DUI["Renderer: App.tsx"]
    DMain["Main process: IPC wrappers, WebTorrent engine, stream server, seeding, plugin host, updater, Discord"]
  end
  subgraph Phone["Android app (Tauri 2)"]
    PUI["Phone UI: MobileApp.tsx and the phone API"]
    PRust["Rust: rqbit engine, stream server"]
    PKotlin["Kotlin: Media3 player, secrets"]
  end
  Shared["Shared renderer code: useShell, pages, hooks"]
  Core["Shared core (src/core): providers, stores, API logic"]
  DUI --> Shared
  PUI --> Shared
  DUI -- "window.chomusuke over IPC" --> DMain
  DMain --> Core
  PUI --> Core
  PUI -- "invoke" --> PRust
  PUI -- "invoke" --> PKotlin
```

Both apps run the same React pages and the same player logic. The code that does not depend on the platform lives in
`src/core`. Each app supplies the rest: files, `fetch` and logging through `installPlatform`, a torrent engine, a stream
server and an audio output. See [The shared core](#the-shared-core) and [Android App](Android-App).

| | Desktop | Android |
|---|---|---|
| Shell | Electron (main process, sandboxed renderer) | Tauri 2 (Rust, Android WebView) |
| Where core runs | Main process (Node) | The page, in the WebView |
| `window.chomusuke` | Preload bridge over IPC | Built in the page by `mobile/ui/api.ts` |
| Torrent engine | WebTorrent (`src/main/engine.ts`) | rqbit (`mobile/src-tauri/src/engine.rs`) |
| Stream server | Node `http` (`src/main/stream-server.ts`) | axum (`mobile/src-tauri/src/stream.rs`) |
| Audio output | `<audio>` element | Media3 player behind an `<audio>`-shaped object |
| Secrets | Electron `safeStorage` | AES-GCM key wrapped by the Android Keystore |
| Plugins, sharing, backup, updates | Yes | Not yet |

## Desktop: the big picture

```mermaid
flowchart LR
  subgraph Renderer["Renderer (React, sandboxed)"]
    UI["Pages and hooks"]
    Audio["&lt;audio&gt; element"]
  end
  subgraph Main["Main process (Node)"]
    IPC["IPC handlers"]
    Registry["Provider registry"]
    Engine["Torrent engine (WebTorrent)"]
    Stream["Stream server (127.0.0.1)"]
    Stores["Library, ratings, playlists, history, settings"]
    Misc["Discord presence, updater"]
  end
  subgraph Hosts["Plugin hosts (one hidden window each)"]
    Worker["Plugin code in a Web Worker"]
  end
  UI -- "window.chomusuke (preload bridge)" --> IPC
  IPC --> Registry
  IPC --> Engine
  IPC --> Stores
  Registry -- "ext:call" --> Worker
  Engine --> Stream
  Audio -- "HTTP Range requests" --> Stream
  Engine <--> Swarm["BitTorrent peers"]
  Registry --> Web["Search sites, indexers, chart APIs"]
  Worker --> Web
```

On the desktop there are three kinds of process:

| Process | Runs | Can do |
|---|---|---|
| **Main** | Node.js | Everything with side effects: network, disk, torrents, native dialogs, secure storage |
| **Renderer** | Chromium, sandboxed, context-isolated | Draw the interface and play audio. It has no network access of its own and no Node |
| **Plugin host** (one per installed plugin) | Hidden Chromium window with a Web Worker | Run one plugin's code, with `fetch` limited to the hosts that plugin declared |

The renderer reaches the main process only through a narrow bridge, `window.chomusuke`, defined in the preload script.
See [Main Process](Main-Process). Most of what the main process does for the renderer is implemented in `src/core`, which
runs inside it; the IPC handlers only check the sender and call into core.

## What happens when you press play

```mermaid
sequenceDiagram
  participant R as Renderer
  participant M as Main (IPC + registry)
  participant P as Plugin host
  participant E as Torrent engine
  participant S as Stream server
  R->>M: search:query "artist"
  M->>P: ext:call search (each enabled plugin)
  P-->>M: results (re-validated by main)
  M-->>R: results with opaque ids
  R->>M: search:open (result id)
  M->>M: resolve id to magnet or .torrent, strip private endpoints
  M->>E: load(torrent)
  E-->>M: metadata, file list
  M-->>R: Album with tracks (track.url points at the stream server)
  R->>S: GET track.url (Range: bytes=0-)
  S->>E: createReadStream(start, end)
  E-->>S: pieces, fetched on demand
  S-->>R: 206 audio bytes, playback starts
```

Key points:

- **Opaque result ids.** Search results reach the renderer as `<providerId>:<hash>` ids. The real link or magnet stays in
  the main process, so a compromised renderer cannot make the app fetch an arbitrary URL.
- **Nothing downloads up front.** Torrents are added with every file deselected. Pieces are only requested when the
  stream server reads a byte range, so playback starts as soon as the first pieces arrive and seeking just asks for
  other pieces.
- **Local playback URL.** `track.url` looks like `http://127.0.0.1:<port>/media/<token>/<infoHash>/<fileIndex>`. The
  token is random per launch.

The Android app follows the same steps without IPC: the page calls core directly, the Rust engine fetches the pieces and
its own stream server serves them. See [Android App](Android-App).

## The shared core

`src/core` holds the logic that does not depend on the platform. It is plain TypeScript that runs in Node (the desktop
main process) and in the phone's WebView.

| Area | Files (in `src/core`) |
|---|---|
| Player API | `api/` (`createCoreApi` in `api/index.ts`): sources, search, ratings, playlists, history and Home, lyrics, provider settings |
| Providers | `providers/` (registry, Internet Archive, Torznab, chart matching, covers, settings store, `build.ts`), and `song-resolver.ts`, which finds a saved song again through them |
| Plugins | `plugin-host/`: manifests, the plugin-to-provider adapter, cookie jar, header rules |
| Albums | `library.ts` (tracks and cover from a file list), `torrent-album.ts` (the album and the files that may be streamed) |
| Stores | `ratings.ts`, `playlists.ts`, `history.ts`, `json-file.ts`, `backup.ts` |
| Home, suggestions, lyrics | `home.ts`, `genres.ts`, `similar.ts`, `lyrics.ts` |
| Network and input rules | `http.ts`, `net.ts`, `source.ts`, `torrent-fetch.ts`, `range.ts` |

### The platform seam

Core never touches the disk, the network stack or the log directly. `src/core/platform.ts` defines what a platform
supplies, and `installPlatform` must run before anything reads a file:

| Member | Meaning | Desktop (`src/main/platform.ts`) | Phone (`mobile/ui/platform.ts`) |
|---|---|---|---|
| `files` | Read, write, rename, copy, make and remove files | `node:fs`, files written with mode 0600 | Tauri `fs` plugin, scoped to `$APPDATA/core`, mode 0600 |
| `logger(scope)` | A scoped logger | electron-log | `console` (logcat) |
| `fetch` (optional) | Where HTTP goes; defaults to the global `fetch` | The global `fetch` | Tauri's `http` plugin, so requests are not bound by browser CORS |

### Building the API

`createCoreApi(deps)` builds the part of `ChomusukeApi` that both apps share. Each app passes in what it owns
(`CoreApiDeps`, `src/core/api/deps.ts`):

| Dependency | Desktop | Phone |
|---|---|---|
| `torrents` | `TorrentEngine` (WebTorrent) | `PhoneTorrents` (`mobile/ui/torrents.ts`, over the Rust engine) |
| `httpSource` | `HttpSource`, for stream plugins | Not supplied |
| `registry`, `settings`, `ratings`, `playlists`, `history`, `artistInfo`, `similarSongs` | Core classes, files under `<userData>` | The same classes, files under the app data folder |
| `rebuildProviders` | Builds providers, including plugins | Builds providers without a plugin runtime |
| `touchAlbum` | Marks a saved album as played | No-op |
| `userAgent` | `Chomusuke/<version> (…)`, for LRCLIB | The same |

On the desktop, `src/main/ipc/*` registers one handler per channel; each calls `assertTrustedSender` and then the matching
method of this API. The rest of `ChomusukeApi` (library, sharing, backup, updates, windows, plugin install) is desktop-only
and implemented in `src/main`. The phone fills those members with stubs.

### Keeping core portable

- Biome's `noRestrictedImports` rule forbids `node:*`, `electron`, `electron-*`, `webtorrent` and `**/main/**` in
  `src/core` (tests excepted).
- `tsconfig.core.json` typechecks `src/core` and `src/shared` with no Node types.
- `npm run check:core` (`scripts/check-core.ts`) bundles every core file with esbuild for a browser. A Node-only import
  fails there even if lint and typecheck were skipped. `src/core/shims/path.ts` stands in for `path`, which
  `parse-torrent` imports. CI does not run this script (see [Build, Test and Release](Build-Test-and-Release)).

## Components

| Component | Location | Details |
|---|---|---|
| Entry, windows, quit sequence | `src/main/index.ts` | [Main Process](Main-Process) |
| IPC handlers (thin wrappers) | `src/main/ipc/` | [Main Process](Main-Process) |
| Player API shared by both apps | `src/core/api/` | [The shared core](#the-shared-core) |
| Platform seam | `src/core/platform.ts`, `src/main/platform.ts`, `mobile/ui/platform.ts` | [The shared core](#the-shared-core) |
| Torrent engine (desktop) | `src/main/engine.ts`, `src/core/torrent-album.ts` | [Torrent Engine and Streaming](Torrent-Engine-and-Streaming) |
| Stream server (desktop) | `src/main/stream-server.ts`, `src/core/range.ts` | [Torrent Engine and Streaming](Torrent-Engine-and-Streaming) |
| Album and track building | `src/core/library.ts` | [Library and Data](Library-and-Data) |
| Saved albums (seeding) | `src/main/seeding.ts` | [Library and Data](Library-and-Data) |
| Ratings, playlists, history, Home | `src/core/ratings.ts`, `playlists.ts`, `history.ts`, `home.ts` | [Library and Data](Library-and-Data) |
| Providers and registry | `src/core/providers/` | [Plugins and Providers](Plugins-and-Providers) |
| Plugin manifests and adapter | `src/core/plugin-host/` | [Plugins and Providers](Plugins-and-Providers) |
| Plugin sandbox and bundled plugins | `src/main/plugin-host/` | [Plugins and Providers](Plugins-and-Providers) |
| Plugin sources | `plugins/` | [Plugins and Providers](Plugins-and-Providers) |
| Discord presence | `src/main/discord.ts` | [Main Process](Main-Process) |
| Auto-update | `src/main/updater.ts`, `update-mode.ts` | [Build, Test and Release](Build-Test-and-Release) |
| Log and crash handling | `src/main/log.ts`, `crash.ts` | [Main Process](Main-Process) |
| React app (desktop) | `src/renderer/src/` | [Renderer](Renderer) |
| Shell wiring shared by both apps | `src/renderer/src/useShell.ts` | [Renderer](Renderer) |
| Android app | `mobile/` | [Android App](Android-App) |
| Types shared by all sides | `src/shared/` | |

## Repository layout

```
src/
  core/            Platform-neutral logic, shared by both apps (no Node, no Electron)
    api/           createCoreApi and one module per area of the player's API
    providers/     MusicProvider interface, registry, Internet Archive, Torznab, charts, covers
    plugin-host/   Plugin manifests, cookie jar, plugin-to-provider adapter
    shims/         Stand-ins for Node modules in the phone build
  main/            Desktop main process: engine, stream server, seeding, IPC wrappers, plugin sandbox host
    ipc/           One module per area, each registers its handlers
    plugin-host/   Sandbox host, bundled plugins, bot-check helper
  preload/         Bridges: index.ts (app), plugin-host.ts (plugin windows)
  renderer/        React app (index.html) and the plugin host page (plugin-host.html)
  shared/          Types and pure helpers used by core, main and renderer
mobile/
  ui/              Phone UI, phone API, native audio and secrets glue (React, built to mobile/dist)
  src-tauri/       Tauri shell: Rust engine and stream server, Android project in gen/android
plugins/
  src/             Bundled plugin sources, one file per plugin, plus sdk.ts and lib/
  index.json       Manifests of the bundled plugins
  build.ts         Bundles each plugin to plugins/dist/
scripts/           check-core.ts
build/             App icons
electron-builder.yml, electron.vite.config.ts, biome.json, tsconfig*.json
```

## Design principles

- **The renderer is untrusted.** Everything it sends is validated again in main, and secrets never travel to it.
- **Third-party data is untrusted.** Plugin output, indexer responses, `.torrent` files and magnet links are all
  re-validated and capped before use. See [Security Model](Security-Model).
- **Nothing persists by accident.** Streamed pieces live in a temporary cache that is wiped on launch and quit, unless the
  user chose to keep or share them. The phone wipes its torrent folder on every launch.
- **Core stays portable.** `src/core` reaches the OS only through `installPlatform`, so the same code runs on both apps.
- **Pure logic is separate and tested.** Navigation, the queue, theming maths, chart matching, magnet sanitising and
  similar code is plain functions with unit tests.

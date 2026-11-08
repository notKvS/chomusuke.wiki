# Architecture

Chomusuke is an Electron app written in TypeScript. The audio never goes through a server of ours: the app joins
torrent swarms itself, and plays the pieces it receives through a small HTTP server that only listens on the local
machine.

## Big picture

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

There are three kinds of process:

| Process | Runs | Can do |
|---|---|---|
| **Main** | Node.js | Everything with side effects: network, disk, torrents, native dialogs, secure storage |
| **Renderer** | Chromium, sandboxed, context-isolated | Draw the interface and play audio. It has no network access of its own and no Node |
| **Plugin host** (one per installed plugin) | Hidden Chromium window with a Web Worker | Run one plugin's code, with `fetch` limited to the hosts that plugin declared |

The renderer reaches the main process only through a narrow bridge, `window.chomusuke`, defined in the preload script.
See [Main Process](Main-Process).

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

## Components

| Component | Location | Details |
|---|---|---|
| Entry, windows, quit sequence | `src/main/index.ts` | [Main Process](Main-Process) |
| IPC handlers | `src/main/ipc/` | [Main Process](Main-Process) |
| Torrent engine | `src/main/engine.ts` | [Torrent Engine and Streaming](Torrent-Engine-and-Streaming) |
| Stream server | `src/main/stream-server.ts`, `range.ts` | [Torrent Engine and Streaming](Torrent-Engine-and-Streaming) |
| Album and track building | `src/main/library.ts` | [Library and Data](Library-and-Data) |
| Saved albums (seeding) | `src/main/seeding.ts` | [Library and Data](Library-and-Data) |
| Ratings, playlists, history, Home | `ratings.ts`, `playlists.ts`, `history.ts`, `home.ts` | [Library and Data](Library-and-Data) |
| Providers and registry | `src/main/providers/` | [Plugins and Providers](Plugins-and-Providers) |
| Plugin host and manifests | `src/main/plugin-host/` | [Plugins and Providers](Plugins-and-Providers) |
| Plugin sources | `plugins/` | [Plugins and Providers](Plugins-and-Providers) |
| Discord presence | `src/main/discord.ts` | [Main Process](Main-Process) |
| Auto-update | `src/main/updater.ts`, `update-mode.ts` | [Build, Test and Release](Build-Test-and-Release) |
| React app | `src/renderer/src/` | [Renderer](Renderer) |
| Types shared by both sides | `src/shared/` | |

## Repository layout

```
src/
  main/            Main process: engine, stream server, stores, providers, IPC
    ipc/           One module per area, each registers its handlers
    providers/     MusicProvider interface, registry, Internet Archive, Torznab, charts, covers
    plugin-host/   Plugin manifests, sandbox host, cookie jar, plugin-to-provider adapter
  preload/         Bridges: index.ts (app), plugin-host.ts (plugin windows)
  renderer/        React app (index.html) and the plugin host page (plugin-host.html)
  shared/          Types and pure helpers used by main and renderer
plugins/
  src/             Bundled plugin sources, one file per plugin, plus sdk.ts and lib/
  index.json       Manifests of the bundled plugins
  build.ts         Bundles each plugin to plugins/dist/
build/             App icons
electron-builder.yml, electron.vite.config.ts, biome.json, tsconfig*.json
```

## Design principles

- **The renderer is untrusted.** Everything it sends is validated again in main, and secrets never travel to it.
- **Third-party data is untrusted.** Plugin output, indexer responses, `.torrent` files and magnet links are all
  re-validated and capped before use. See [Security Model](Security-Model).
- **Nothing persists by accident.** Streamed pieces live in a temporary cache that is wiped on launch and quit, unless the
  user chose to keep or share them.
- **Pure logic is separate and tested.** Navigation, the queue, theming maths, chart matching, magnet sanitising and
  similar code is plain functions with unit tests.

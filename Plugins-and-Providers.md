# Plugins and Providers

Chomusuke has no catalogue of its own. Music is found through **providers**, and Explore lists come from **charts**. Both
are built from the same pieces.

## Providers (`src/core/providers/`)

Providers are in `src/core`, so the Android app uses them too. Only plugins are desktop-only (see
Plugins below). A provider implements `MusicProvider` (`types.ts`):

| Member | Meaning |
|---|---|
| `id`, `name` | Stable id (`[a-z0-9-]`) and display name |
| `layout` | `cards` (artwork) or `list` (torrent releases) |
| `delivery` | `torrent` (the default) or `http` (direct audio files, from stream plugins) |
| `search(query, signal, page?)` | Returns albums and songs; `hasMore` drives *Load more* |
| `open(album, signal?)` | Turns a chosen result into a `Playable`: a magnet or `.torrent` bytes, plus hints |
| `categories`, `browse(...)`, `region` | Optional: makes the provider browsable in Explore |
| `chart` | Optional: a chart source that is only browsed, never searched |

`ProviderAlbum.ref` is a private locator (archive id, magnet, indexer link). It never reaches the UI: results carry an
opaque id instead.

Kinds of provider, wired up in `build.ts` (`buildProviders`):

| Kind | Source | Notes |
|---|---|---|
| `archive` | Internet Archive (`archive.ts`) | Always present, cannot be removed. Every item has a `.torrent` with web seeds |
| `torznab` | A Torznab indexer the user adds (`torznab.ts`) | Audio categories 3000-3999 only, sorted by seeders; the API key is encrypted |
| `plugin` (torrent) | An installed plugin | Search sites, trackers, Internet Archive collections |
| `plugin` (stream) | An installed plugin | Services with direct audio URLs. Played by `HttpSource` |
| `plugin` (chart) | An installed chart plugin | Browse only; entries open by finding a release elsewhere |

`buildProviders` takes an optional `pluginRuntime`. Only the desktop supplies one, so on the phone the `plugin` rows are
left out.

### The registry (`src/core/providers/registry.ts`)

- **Order** follows the settings: Internet Archive, Torznab indexers, then plugins.
- **Search** fans out to every non-chart provider with `Promise.allSettled`. Each gets a 25-second timeout, and a failure
  shows as an error on that provider's section only.
- **Result ids** are `<providerId>:<sha256(ref) first 24 hex>`. The registry remembers up to 5,000 and resolves them in
  `open`; an expired id gives "search result has expired".
- **Paging:** pages 1 to 20. Songs only come with page 1.
- **Browse** results are cached for 10 minutes (200 entries). After browsing, missing covers are filled for up to 8 s.
- **`findRelease`** opens a chart entry: it builds up to three queries, searches the torrent providers, ranks the
  releases, and tries the top three until one opens.

### Chart matching (`src/core/providers/chart-match.ts`)

Queries, most specific first: artist + title; for songs, lead artist + album; then lead artist + title.

`scoreRelease` rejects releases with no seeders, knock-off words (karaoke, tribute, cover, instrumental, nightcore…)
unless the chart entry has them too, the wrong lead artist, or title coverage under 75%. A song may match through its
album, or a discography release with a penalty. The score is title match (up to 60) plus seeding (up to 40, logarithmic)
minus extra words and penalties. After the album loads, `findTrack` picks the exact song, and the chart song starts
playing.

### Covers (`src/core/providers/covers.ts`)

Chart entries without artwork get a cover from the iTunes Search API: https and `itunes.apple.com` only, 20 lookups per
minute, 4 at a time, 6-second timeout, only `mzstatic.com` images (resized to 600x600), and a session cache that also
remembers misses.

## Plugins (`src/core/plugin-host/`, `src/main/plugin-host/`, `plugins/`)

The manifests, the plugin-to-provider adapter and the cookie jar are in `src/core/plugin-host/`. The sandbox host, the
bundled plugins and the bot-check helper are in `src/main/plugin-host/`. Plugins run only in the desktop app: the phone
has no plugin runtime.

A plugin is one JavaScript file plus a manifest. Three types:

- **torrent**: exports `search()` and optionally `browse()`; returns results with a magnet, a `.torrent` link or an info
  hash.
- **stream**: exports `search()`, `open()` and optionally `browse()`. Search results carry an `id`; `open` turns one into
  tracks with https audio URLs on declared hosts, which the desktop plays through `HttpSource` (see
  [Torrent Engine and Streaming](Torrent-Engine-and-Streaming)).
- **chart**: exports `browse()`; returns songs and albums (title and artist). It never supplies torrents.

### Manifest (`manifest.ts`)

| Field | Rules |
|---|---|
| `manifestVersion` | Must be 1 |
| `id` | `^[a-z0-9][a-z0-9-]{0,31}$` |
| `type` | `torrent`, `stream` or `chart` |
| `name`, `version`, `code` | `code` is an https URL, resolved against the repository URL |
| `hosts` | 1 to 10 hostnames or `*.domain`. The **only** hosts the plugin may contact |
| `categories` | Up to 20; required for charts |
| `options` | Up to 10 `string` or `boolean` options, with `label`, `description`, `placeholder`, `secret`, `required`, `default` |
| `region` | Charts: which option holds the country and which categories follow it |
| `setup` | Text for the setup window |
| `session` | Keep cookies in memory (used by RuTracker's login) |
| `enabledByDefault` | Defaults to true |

A repository holds up to 40 plugins and its index is at most 512 KB.

### Install flow (`src/main/ipc/providers.ts`, `src/core/providers/settings.ts`)

1. The user gives a repository URL (https; plain http only for a private network).
2. Main downloads the index (512 KB, 20 s), validates it, then downloads each plugin's code (2 MB each).
3. The repository must match the page: charts install under Settings → Charts, plugins under Settings → Plugins.
4. The code is saved as `<userData>/plugins/<id>.js` and its SHA-256 goes into `providers.json`. At load the hash must
   match, otherwise the plugin is skipped as modified on disk. Manifests are re-validated at load.
5. Options and secrets survive an update only when the repository and hosts are unchanged.
6. At most 50 plugins and 20 Torznab indexers.

Bundled plugins are embedded in the app (`src/main/plugin-host/defaults.ts`, `?raw` imports of `plugins/dist`) under the pseudo repository
`https://bundled.chomusuke.invalid/plugins/index.json`. At each launch they are installed or updated unless the user
removed them.

### Bundled plugins

| Type | Plugins | Default |
|---|---|---|
| Chart | Spotify charts, YouTube Music charts, Apple Music charts, ListenBrainz charts | On |
| Torrent (Internet Archive collections) | Live Music Archive, Jamendo, Free Music Archive, Netlabels, Great 78 Project, Public domain classical | On |
| Stream | Audius, SoundCloud, JioSaavn, YouTube Music | On |
| Torrent (tracker templates) | The Pirate Bay, 1337x, Nyaa (audio), Knaben, LimeTorrents, RuTracker, Rutor, BitSearch, GloTorrents, TorrentDownload, TorrentDownloads, TorrentGalaxy, bt.etree, RockBox | Off |

### Writing a plugin

- Sources are in `plugins/src/*.ts`, and `plugins/src/sdk.ts` holds the types (`ProviderPlugin`, `ChartPlugin`,
  `TorrentResult`, `ChartEntry`, `Paged<T>`). There is no runtime SDK: a plugin gets `fetch` and what a Web Worker offers.
- `plugins/src/lib/torrent-kit.ts` has helpers for tracker scrapers (magnet building with public trackers, mirror
  choice, regex HTML scraping, release-name parsing, Cloudflare challenge detection).
- `plugins/src/lib/archive-collection.ts` builds an Internet Archive collection plugin from a scope and categories.
- `plugins/build.ts` (`npm run build:plugins`) bundles each file with Vite into `plugins/dist/<name>.js`.
- Every manifest in `plugins/index.json` needs a matching source file; `plugins/test/repository.test.ts` checks that.

## The sandbox (`src/main/plugin-host/host.ts`, `src/renderer/src/plugin-host.ts`)

```mermaid
flowchart LR
  Main["Main: PluginHost"] -- "ext:load {code, hosts}" --> Page["Hidden page (plugin-host.html)"]
  Main -- "ext:call {method, args}" --> Page
  Page -- "postMessage" --> Worker["Blob module Worker (plugin code)"]
  Worker -- "fetch (declared hosts only)" --> Net["Network"]
  Page -- "ext:reply (size capped)" --> Main
```

- **One window per plugin**, hidden, with `sandbox`, `contextIsolation`, no Node, and an in-memory session partition
  `plugin-<id>-<sha12>` (nothing is written to disk).
- **Network policy:** the session cancels every request except the plugin's own page and https requests (no port) to a
  declared host. Origin and Referer are stripped, and CORS headers are injected so `fetch` works from a worker.
- **Page CSP:** `default-src 'none'; script-src 'self' blob:; worker-src blob:; connect-src https:`, narrowed at load to
  the declared hosts.
- **The code never runs in the page**: it is loaded as a module in a Web Worker through blob URLs.
- **Limits:** start 15 s, each call 20 s (a timeout destroys the window; the next call restarts it), replies at most
  1,000,000 characters, errors truncated to 300 characters, and replies are accepted only for requests that were
  actually sent.
- **Cookies:** only for plugins with `session: true`. Stored in memory per plugin and host (50 per host, strict name and
  value checks), never in the browser's cookie store.
- **Credentials:** options marked `secret` are encrypted with Electron `safeStorage` (DPAPI, Keychain or libsecret) and
  only decrypted in main when a call is made. If secure storage is unavailable, saving fails; there is no plaintext
  fallback. A required option that is missing blocks the search with a "needs your…" message.

### Everything a plugin returns is re-validated (`src/core/plugin-host/provider.ts`, `manifest.ts`)

- At most 100 results; control characters stripped; title 300 and artist 120 characters.
- A link must be a `magnet:?` (up to 8192 characters), an https URL on a declared host with no port, or a 40-hex hash.
- Artwork must be https, year four digits, up to four tags of 12 characters.
- Magnets pass through `sanitizeThirdPartyMagnet`; downloaded `.torrent` files (10 MB, 20 s) through
  `stripPrivateEndpoints`.
- Chart entries need a title and an artist, are de-duplicated, and are capped at 100.
- Stream results need a title and an `id`. Each track's URL must be https with no port on a declared host (up to 500
  tracks per album), and the request headers a plugin may ask for are limited to a short list.

## Torznab (`src/core/providers/torznab.ts`)

Search uses `t=search&cat=3000&limit=50&extended=1` with offset paging; browse offers Popular audio, MP3, Lossless and
Other audio. The XML parser (`fast-xml-parser`) rejects DOCTYPE and ENTITY declarations. The URL must be http or https
with no credentials or query; plain http only for private hosts, because the key travels in the query. The API key is
encrypted (with `safeStorage` on the desktop, with the Keystore-backed secret box on the phone), never sent to the
renderer (only `hasApiKey`), and re-typed only when the indexer's origin changes.

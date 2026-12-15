# Torrent Engine and Streaming

## The engine (`src/main/engine.ts`)

`TorrentEngine` owns the single WebTorrent client and turns torrents into albums. This is the desktop engine. The Android
app has its own, written in Rust: see [Android App](Android-App). Both build albums with the same core code
(`src/core/torrent-album.ts`) and implement the same `TorrentSource` interface that the shared API uses.

Client options:

| Option | Value | Why |
|---|---|---|
| `natUpnp`, `natPmp` | off | Never open ports on the user's router without being asked |
| `utp` | off | WebTorrent retries uTP several times before using TCP, which stalls about 30 s per peer on networks that drop UDP |

### Accepted input (`src/core/source.ts`, `src/core/torrent-fetch.ts`)

- a 40-character info hash,
- a `magnet:?` link with a valid `btih` (hex or base32),
- an https URL to a `.torrent` file (downloaded with a 10 MB cap and a 20 s timeout),
- a local `.torrent` file chosen in a native dialog (10 MB cap).

Input over 8192 characters, or with embedded credentials, is rejected. The magnet parameters `xs` and `as` are stripped
because WebTorrent would fetch them over http with no size cap.

### Loading a torrent

1. Concurrent loads of the same magnet are de-duplicated.
2. The torrent is added with every file **deselected**, so nothing downloads yet.
3. The store folder is chosen by the engine: `<cache>/<random uuid>`, or the library folder for saved albums. It is
   never derived from the torrent's own name, which a hostile torrent could set to `../../somewhere`.
4. The engine waits up to 90 seconds for metadata ("No peers answered…").
5. `toAlbum` checks the result before the UI sees it:
   - the engine checks that the store folder is inside the cache or the library, and that every file path resolves inside
     it (this needs `node:path`, so it stays in `src/main`);
   - `albumFromTorrent` (`src/core/torrent-album.ts`) rejects `..` and absolute paths, applies the caps against hostile
     metadata (50,000 files, 5,000 tracks, 64 MiB piece length) and rejects a torrent with no audio.
6. `buildLibrary` (`src/core/library.ts`, see [Library and Data](Library-and-Data)) picks the playable tracks and cover.

Each track gets `id = <infoHash>:<fileIndex>` and `url = <streamBase>/<infoHash>/<fileIndex>`. `albumFromTorrent` also
returns a `servable` map that limits what the stream server may serve to audio files and the cover, each with a fixed MIME
type chosen from the extension.

### Piece selection

There is no custom piece-priority code. Files stay deselected, and when the stream server reads a range it calls
`file.createReadStream({start, end})`, which makes WebTorrent request the pieces for that range first. *Save offline*
(`keep`) selects every servable file so the whole album downloads.

### Sharing

`setSharing(enabled, uploadLimit)`:

- the upload limit is applied with `client.throttleUpload`;
- when sharing is off, every connection's `unchoke` is replaced by a no-op and the peer is choked. Downloads work and
  nothing uploads, including on connections made later.

### Stats

`stats()` (peers, speeds, uploaded) is pushed to the renderer every second. `details()` returns files, trackers, pieces,
comment and creator for the details panel. `activity()` and `totals()` feed the saved-albums page.

## The stream server (`stream-server.ts`, `range.ts`)

`src/main/stream-server.ts` is a plain `http.createServer` on `127.0.0.1` with a random port. The range parser,
`parseRange`, is in `src/core/range.ts`; the phone's Rust server follows the same rules. The renderer's `<audio>` element and cover images load
from it.

```
http://127.0.0.1:<port>/media/<64-hex token>/<40-hex infoHash>/<fileIndex>
```

| Rule | Detail |
|---|---|
| Methods | GET and HEAD only (405 otherwise) |
| Token | 32 random bytes per launch, compared with `timingSafeEqual` |
| Host header | Must be exactly `127.0.0.1:<port>`, which blocks DNS-rebinding attempts (403) |
| Headers | `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, `Cache-Control: no-store`, `Accept-Ranges: bytes` |
| Range | Single-range `bytes=a-b`, `a-` and `-n`. Answers 206 with `Content-Range`, 416 when unsatisfiable, and ignores malformed headers by sending the whole file |
| Backpressure | A `take()` generator caps output at the requested length. The torrent stream is torn down when the player aborts, which happens on every seek |

The renderer's Content Security Policy allows exactly this origin: `media-src http://127.0.0.1:*` and the same for images.

## Stream plugins (`src/main/http-source.ts`)

A `stream` plugin finds plain https audio files instead of a torrent (see [Plugins and Providers](Plugins-and-Providers)).
`HttpSource` makes an album of them with `source: 'http'` and serves them through the same stream server: it proxies each
request to the upstream with the same `Range`, so playback starts with the first bytes and a seek fetches from the new
position.

- Nothing is fetched until a track plays. A first one-byte request learns the file's length and whether the server honours
  `Range`; the result is trusted for 10 minutes. A server that ignores `Range` is read from the start and the bytes before
  the requested position are skipped.
- Only public https hosts are contacted, on the default port with no credentials in the URL. The host name and what it
  resolves to are both checked, on every redirect hop (at most 5). Cookies and `Authorization` are dropped when a redirect
  leaves the origin.
- A link that answers 403, 404 or 410 (signed URLs expire) is looked up again once.
- Only `audio/*` and `image/*` types from the server are passed on, never `image/svg+xml`.
- Up to 50 albums are kept, oldest dropped first. This is desktop-only: the phone does not supply an HTTP source.

## Third-party torrent data

Before a torrent from a plugin or indexer reaches the engine (`src/core/net.ts`):

- `sanitizeThirdPartyMagnet` keeps only `xt`, `dn`, public trackers (udp, http, https, wss) and public https web seeds. It
  drops `x.pe` peer addresses, so a result can never point the client at the user's own network.
- `stripPrivateEndpoints` removes private or non-https web seeds and private trackers from third-party `.torrent`
  files.
- `isPrivateHost` recognises loopback, RFC 1918, link-local, IPv4-mapped IPv6, `fc00::/7`, `fe80::/10`, `localhost`,
  single-label names and `.local`, `.lan`, `.home.arpa`, `.internal`.

## HTTP from core (`src/core/http.ts`)

Used for repositories, indexers, `.torrent` downloads and the lyrics and suggestion services: https only (plain http only
where explicitly allowed for private hosts), manual redirects with at most 5 hops and a host check on every hop, a body
size cap checked against `Content-Length` and while streaming, and a timeout. A redirect to a `magnet:` link is returned
as a magnet instead of followed. Requests go through the platform's `fetch` (`platformFetch` in
`src/core/platform.ts`): Node's on the desktop, Tauri's `http` plugin on the phone.

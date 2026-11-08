# Torrent Engine and Streaming

## The engine (`src/main/engine.ts`)

`TorrentEngine` owns the single WebTorrent client and turns torrents into albums.

Client options:

| Option | Value | Why |
|---|---|---|
| `natUpnp`, `natPmp` | off | Never open ports on the user's router without being asked |
| `utp` | off | WebTorrent retries uTP several times before using TCP, which stalls about 30 s per peer on networks that drop UDP |

### Accepted input (`source.ts`, `torrent-fetch.ts`)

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
   - the store folder must be inside the cache or the library, and every file path must resolve inside it;
   - caps against hostile metadata: 50,000 files, 5,000 tracks, 64 MiB piece length;
   - a torrent with no audio is rejected.
6. `buildLibrary` (see [Library and Data](Library-and-Data)) picks the playable tracks and cover.

Each track gets `id = <infoHash>:<fileIndex>` and `url = <streamBase>/<infoHash>/<fileIndex>`. A `servable` map limits
what the stream server may serve to audio files and the cover, each with a fixed MIME type chosen from the extension.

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

A plain `http.createServer` on `127.0.0.1` with a random port. The renderer's `<audio>` element and cover images load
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

## Third-party torrent data

Before a torrent from a plugin or indexer reaches the engine (`net.ts`):

- `sanitizeThirdPartyMagnet` keeps only `xt`, `dn`, public trackers (udp, http, https, wss) and public https web seeds. It
  drops `x.pe` peer addresses, so a result can never point the client at the user's own network.
- `stripPrivateEndpoints` removes private or non-https web seeds and private trackers from third-party `.torrent`
  files.
- `isPrivateHost` recognises loopback, RFC 1918, link-local, IPv4-mapped IPv6, `fc00::/7`, `fe80::/10`, `localhost`,
  single-label names and `.local`, `.lan`, `.home.arpa`, `.internal`.

## Main-process HTTP (`http.ts`)

Used for repositories, indexers and `.torrent` downloads: https only (plain http only where explicitly allowed for private
hosts), manual redirects with at most 5 hops and a host check on every hop, a body size cap checked against
`Content-Length` and while streaming, and a timeout. A redirect to a `magnet:` link is returned as a magnet instead of
followed.

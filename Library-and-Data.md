# Library and Data

How a torrent becomes an album, and everything the app remembers.

## Albums and tracks (`src/main/library.ts`)

`buildLibrary(torrentName, files)` turns a torrent's file list into an album:

- skips dot files, `__MACOSX` and padding files;
- picks **one best file per song**. Format rank is mp3, then m4a/aac, then opus/ogg, then flac, then wav, and low-bitrate
  or archive.org derivative files (`_vbr`, `_NNkb`) are ranked down;
- sorts by folder, track number, then title;
- splits "Artist - Title" when every track shares an artist prefix;
- picks a cover from images up to 15 MB, scored by name hints such as `cover`, `folder` and `front`.

### Song identity (`src/shared/fingerprint.ts`)

| Identity | Format | Meaning |
|---|---|---|
| `trackKey` | the file path inside the torrent, lower-cased, without extension or derivative suffix | `01_Song.flac` and `01_Song_vbr.mp3` are the same song |
| `songId` | `<infoHash>:<trackKey>` | this exact file in this exact torrent |
| `songFingerprint` | normalised artist and title joined together, with release tags and "feat." removed | the same song in a different release. Undefined for generic titles such as "Track 01" |

Ratings and playlists match by `songId` first and then by fingerprint, so a like follows the song across releases.

### Song references (`song-ref.ts`)

`sanitizeSongRef` is the one validator shared by ratings, playlists and backups: title up to 300 characters, artist 200,
key 1024, and the magnet is re-sanitised, falling back to a bare `magnet:?xt=urn:btih:<hash>`.

## Saved and shared albums (`src/main/seeding.ts`)

`SeedLibrary` keeps music on disk and shares it. There are two lists, each capped at 1,000 albums:

| List | How an album gets there | Lifetime |
|---|---|---|
| **Kept** | The user pressed *Save offline*; downloaded in full | Never evicted |
| **Streamed** | Played this or an earlier session; whatever pieces were fetched | Within a size cap (1, 2, 5, 10 or 20 GB), least recently played removed first, and only while *seed streamed music* is on |

Layout under `<userData>/library/`: `library.json` (sharing settings and both lists), `torrents/<hash>.torrent` and
`data/<hash>/`.

How it behaves:

- Albums download into the session cache first and are moved into the library on quit (`adopt`: a rename, or a copy when
  the cache is on another drive).
- Removing an album only forgets it. Its files are deleted by `purge()` on quit or startup, once the torrent client has
  let go of them. `purge` also removes folders no entry owns (for example after a crash).
- At startup `seedLibrary()` reloads every saved album from its stored `.torrent` file and calls `keep()` for kept ones,
  but only when sharing is on.

Sharing defaults: sharing on, seed saved albums on, seed streamed music on, 2 GB of streamed music, no upload limit
(choices: 64 KB/s to 5 MB/s), Discord status on, developer tools off.

## Ratings (`ratings.ts`)

`ratings.json`, at most 20,000 songs. Each entry has a song reference, a rating of +1 or -1, and `ratedAt`. In the
renderer, a disliked song is skipped when an album plays on (never when the user picks it explicitly).

## Playlists (`playlists.ts`)

`playlists.json`, at most 500 playlists of 5,000 songs each. Ids are UUIDs, duplicate songs are dropped, and every change
is saved immediately. A playlist can mix songs from any torrent and provider; the renderer plays them as a queue that
loads each song's torrent in the background.

## Play history and Home (`history.ts`, `home.ts`, `genres.ts`)

- `history.json` keeps the last 500 plays. A play counts after about 30 seconds of listening (or half of a short song).
  Replaying the same song is collapsed. `topArtists()` scores 1 per play and 2 for the newest 30, using the lead artist.
- `planHome` decides the Home shelves:
  - **No history:** one random chart shelf, "Popular on <chart>", preferring a songs or most-played category.
  - **With history:** up to two "More from <artist>" search shelves, plus one genre chart shelf.
- Genres come from MusicBrainz tags for the top two artists (`genres.ts`): a request needs a score of at least 90 and an
  exact name match, runs at most one per 1.1 seconds, is cached for the session, and a failed artist is not retried for
  5 minutes. A regex maps tags (k-pop, hip-hop, r&b, electronic, latin, country, jazz, classical, soundtrack,
  alternative, rock, pop) to chart category ids.

## Backup (`backup.ts`)

A single JSON file (`format: "chomusuke-backup"`, `version: 1`) with ratings, playlists, kept albums (as info hash, title,
artist and magnet) and the renderer's appearance (up to 20,000 characters).

Import limits: 20 MB, 1,000 albums, newer versions refused. Everything is re-validated and re-sanitised. Ratings merge
by newest `ratedAt`, playlists by newest `updatedAt`, and missing albums are re-downloaded one at a time in the background.
Sharing settings, history and provider settings are not included.

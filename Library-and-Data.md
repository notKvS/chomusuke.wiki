# Library and Data

How a torrent becomes an album, and everything the app remembers. Everything here is in `src/core` and shared with the
Android app, except saved and shared albums (`src/main/seeding.ts`) and the backup file handling in
`src/main/ipc/backup.ts`, which are desktop-only. On the phone the stores live in the app data folder (see
[Android App](Android-App)).

## Albums and tracks (`src/core/library.ts`)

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

### Song references (`src/core/song-ref.ts`)

`sanitizeSongRef` is the one validator shared by ratings, playlists and backups: title up to 300 characters, artist 200,
key 1024, and the magnet is re-sanitised, falling back to a bare `magnet:?xt=urn:btih:<hash>`.

### Opening a saved song (`src/core/song-resolver.ts`)

A like or a playlist entry opens from the source it was saved from (its magnet, or its stream plugin). If that fails, the
resolver tries the other providers of the same kind in the user's order, then the other kind, and accepts only a release
that holds the same artist and title (and a similar length when both are known). When the song came from somewhere else, the
renderer is given a notice.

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

## Ratings (`src/core/ratings.ts`)

`ratings.json`, at most 20,000 songs. Each entry has a song reference, a rating of +1 or -1, and `ratedAt`. In the
renderer, a disliked song is skipped when an album plays on (never when the user picks it explicitly).

## Playlists (`src/core/playlists.ts`)

`playlists.json`, at most 500 playlists of 5,000 songs each. Ids are UUIDs, duplicate songs are dropped, and every change
is saved immediately. A playlist can mix songs from any torrent and provider; the renderer plays them as a queue that
loads each song's torrent in the background.

## Play history and Home (`src/core/history.ts`, `home.ts`, `genres.ts`, `similar.ts`)

- `history.json` keeps the last 500 plays. A play counts after about 30 seconds of listening (or half of a short song).
  Replaying the same song is collapsed. `topArtists()` scores 1 per play and 2 for the newest 30, using the lead artist.
- `planHome` decides the Home shelves:
  - **No history:** one random chart shelf, "Popular on <chart>", preferring a songs or most-played category.
  - **With history:** for each of the top two artists, a "More from <artist>" search shelf and, when MusicBrainz knows the
    artist, an "If you like <artist>" shelf of songs by similar artists; plus up to one genre chart shelf.
- Similar artists come from ListenBrainz (`similar.ts`). It needs the artist's MusicBrainz id, which `genres.ts` looks up.
  The songs offered skip anything played lately or already rated. The same data feeds the *radio*: when an album or queue
  ends, the renderer asks for songs by similar artists and plays the first one a plugin can find (on unless turned off in
  Settings → Sharing).
- Genres come from MusicBrainz tags for the top two artists (`genres.ts`): a request needs a score of at least 90 and an
  exact name match, runs at most one per 1.1 seconds, is cached for the session, and a failed artist is not retried for
  5 minutes. A regex maps tags (k-pop, hip-hop, r&b, electronic, latin, country, jazz, classical, soundtrack,
  alternative, rock, pop) to chart category ids.

## Backup (`src/core/backup.ts`, `src/main/ipc/backup.ts`)

`src/core/backup.ts` builds and parses the file. `src/main/ipc/backup.ts` shows the dialogs, reads and writes it, and
re-downloads missing albums. The phone has no backup yet.

A single JSON file (`format: "chomusuke-backup"`, `version: 1`) with ratings, playlists, kept albums (as info hash, title,
artist and magnet) and the renderer's appearance (up to 20,000 characters).

Import limits: 20 MB, 1,000 albums, newer versions refused. Everything is re-validated and re-sanitised. Ratings merge
by newest `ratedAt`, playlists by newest `updatedAt`, and missing albums are re-downloaded one at a time in the background.
Sharing settings, history and provider settings are not included.

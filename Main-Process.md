# Main Process

Everything in `src/main/` runs in the Electron main process. It owns the network, the disk, the torrent client and the
settings. The renderer asks it to do things over IPC. The logic behind most of those calls (providers, stores, search,
Home, lyrics) is in `src/core`, which also runs here; `src/main` supplies the Node parts and wires them together. See
[Architecture](Architecture#the-shared-core).

## Windows

| Window | Purpose |
|---|---|
| Main window | 1280x820 (minimum 940x600), hidden title bar with a colour overlay. `sandbox`, `contextIsolation` and `webSecurity` on, `nodeIntegration` off. Preload: `out/preload/index.cjs` |
| Plugin host window | One hidden window per installed plugin. See [Plugins and Providers](Plugins-and-Providers) |

Other window behaviour:

- Only one instance runs (`requestSingleInstanceLock`). A second launch focuses the existing window.
- Popups are denied, navigation away from the current page is blocked, and `<webview>` is disabled.
- All permission requests (camera, notifications and so on) are denied.
- DevTools (F12, Ctrl+Shift+I) work from source, and in an installed app only when *Developer tools* is switched on in
  Settings. Ctrl+Shift+P toggles DevTools for plugin windows.
- If the renderer crashes it is reloaded. Closing the window quits the app.
- There is no tray icon and no global shortcut code: media keys come from the Media Session API in the renderer.

## Startup sequence

0. At module load: install the Node platform into core (`installNodePlatform`: files and log), then start watching for
   crashes. Nothing reads a file before this.
1. Deny permissions on the default session.
2. Wipe and recreate the session cache folder.
3. Load provider settings, then install or update the bundled plugins.
4. Load the saved-albums library, then ratings, playlists and play history.
5. Purge files that no saved album owns.
6. Start the stream server.
7. Create the torrent engine and the HTTP source for stream plugins, and apply the sharing settings.
8. Create the updater, build the core API (`createCoreApi`) and register all IPC handlers.
9. Open the main window.
10. In the background: start seeding saved albums, then start the update checks.
11. Every second, push torrent stats to the renderer.

## Quit sequence

Quitting is intercepted once so the app can save what the user would expect to keep:

1. Dispose plugin hosts and Discord presence.
2. If *seed streamed music* is on, record the torrents that downloaded something this session as "streamed" albums.
3. Release those torrents without deleting their files, and move each album's folder from the cache into the library.
4. Destroy the torrent engine and close the stream server.
5. Enforce the streamed-music size cap (or clear streamed albums if that option is off).
6. Purge unowned folders and delete the cache.
7. If an update is waiting, install it, then exit.

## The preload bridge

`src/preload/index.ts` exposes one object, `window.chomusuke`, typed as `ChomusukeApi` in `src/shared/types.ts`. It
contains narrow wrapper functions over `ipcRenderer.invoke` (and `send`, for log lines). The renderer never gets
`ipcRenderer` itself. The Android app builds the same object without IPC; see [Android App](Android-App).

| Channel group | Examples |
|---|---|
| `source:` | load a magnet, hash or `.torrent` URL; open a local `.torrent` file |
| `search:` / `explore:` | search, Home shelf searches, load more results, open a result, list and browse charts |
| `providers:` / `plugins:` | list sources, save Torznab indexers, install plugins from a repository, set plugin options, test |
| `torrent:` | details, save the `.torrent`, copy the magnet |
| `library:` / `sharing:` | saved albums, keep and remove, sharing settings |
| `ratings:` / `playlists:` | likes and dislikes, playlist CRUD |
| `history:` / `home:` / `radio:` | record plays, home shelves, similar songs, songs to play when the music ends |
| `lyrics:` | lyrics for the playing song |
| `presence:` | Discord status |
| `backup:` | export and import |
| `update:` | state, check, download (opens the release page where the app cannot update itself), install |
| `ui:` / `window:` | window zoom and title-bar colours, minimise, maximise and close, whether the window is maximised |
| `logs:` / `crash:` | write a log line, open the log folder, save the log as a file, report a crash |

Three events are pushed from main to renderer: `torrent:stats` (every second), `update:state` and `window:maximized`.

A second preload, `src/preload/plugin-host.ts`, exposes `window.chomusukeHost` to the hidden plugin pages only.

## IPC handlers

`src/main/ipc/` has one module per area (providers, sources, search, torrent, library, ratings, playlists, home,
presence, backup, update, logs, lyrics, window). Each exports `register(deps)`, where `deps` (`IpcDeps`) holds the shared
objects: `api` (the core API from `createCoreApi`), the torrent engine, the settings and stores, the saved-albums
library, Discord presence, the plugin runtime and the updater.

Most handlers are thin: they check the sender and call one method of `api`. The logic and the input validation for
sources, search, ratings, playlists, history and Home, lyrics and provider settings are in `src/core/api/`, so the phone
gets the same behaviour. Handlers that need Electron or the engine (native dialogs, the saved-albums library, torrent
details, backup files, plugin install and test, updates, window chrome) do their work in `src/main`.

Rules every handler follows:

- **Trusted sender.** The first line is `assertTrustedSender(event)` (`ipc/guard.ts`): it throws unless the call came from
  the main window's main frame.
- **Validate everything.** Info hashes must match `/^[a-f0-9]{40}$/` (`isInfoHash`, `src/core/song-ref.ts`), queries are
  capped at 200 characters (`src/core/api/search.ts`), title and artist hints are trimmed and capped at 200
  (`src/core/api/sources.ts`), file names are sanitised (`safeFileName` in `guard.ts`), colours must be `#rrggbb`.
- **Safe errors.** Only `SourceError` messages reach the UI. Any other failure becomes a generic message
  (`toResult` in `src/core/api/sources.ts`).
- **Song details come from the engine.** For ratings and playlists the renderer sends only an info hash and a track key;
  the API looks up the title and artist from the loaded torrent (or the loaded http album).
- **Logged.** `handle()` in `guard.ts` wraps `ipcMain.handle`: it logs each call with its arguments, how long it took and
  how it failed. Polled channels are logged only on failure, and the arguments of `plugins:set-options` are hidden.

## Discord presence

`discord.ts` uses `@xhayper/discord-rpc` to show *Listening to Chomusuke* with the song, artist, album, a progress bar
and a "Get Chomusuke" button. Updates are debounced by 1.5 seconds, a paused song clears the status, and it retries every
30 seconds while Discord is not running. A cover that only exists as a localhost URL is replaced by a public cover found
through the iTunes Search API. It is switched with *Discord status* in Settings.

## Logs and crashes

`log.ts` wraps electron-log. The main process, the player window and the plugin sandboxes all write to
`<userData>/logs/main.log` (about 1 MB, with the previous file kept as `main.old.log`) and to the terminal. Secrets are
scrubbed from every line: the stream token in media URLs and values such as API keys or passkeys in URLs. Settings →
Updates can open the log folder or save the log as a text file (`logs:open`, `logs:export`).

An uncaught error in main, a renderer that is gone, or the page reporting that it can no longer draw itself
(`crash:report`) ends in a native dialog (`crash.ts`) with *Share with developer*, *Restart* and *Quit*.

## Files on disk

| Path | Contents |
|---|---|
| `<userData>/library/library.json` | Sharing settings, saved albums, streamed albums |
| `<userData>/library/torrents/<infoHash>.torrent` | Torrent metadata of each remembered album |
| `<userData>/library/data/<infoHash>/` | Audio and cover files of each remembered album |
| `<userData>/ratings.json` | Likes and dislikes |
| `<userData>/playlists.json` | Playlists |
| `<userData>/history.json` | Last 500 plays |
| `<userData>/providers.json` | Enabled sources, plugin manifests, encrypted secrets, removed bundled plugins |
| `<userData>/plugins/<id>.js` | Installed plugin code |
| `<userData>/logs/main.log`, `main.old.log` | The app log |
| `<os temp>/chomusuke-cache/<uuid>/` | Streamed pieces of this session, wiped on launch and quit |

All JSON stores share one writer (`src/core/json-file.ts`, which reaches the disk through the platform's file store): write
to `<file>.tmp` with mode 0600, copy the old file to `.bak`, then rename. A damaged file is renamed `<file>.corrupt-<timestamp>` and the `.bak` is used instead. Every file carries
`version: 1`.

The renderer keeps only interface settings in `localStorage` (volume, appearance, sidebar state, chart regions).
Appearance is carried between computers by the backup file.

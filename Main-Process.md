# Main Process

Everything in `src/main/` runs in the Electron main process. It owns the network, the disk, the torrent client and the
settings. The renderer asks it to do things over IPC.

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

1. Deny permissions on the default session.
2. Wipe and recreate the session cache folder.
3. Load provider settings, then install or update the bundled plugins.
4. Load the saved-albums library, then ratings, playlists and play history.
5. Purge files that no saved album owns.
6. Start the stream server.
7. Create the torrent engine and apply the sharing settings.
8. Create the updater and register all IPC handlers.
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
contains narrow wrapper functions over `ipcRenderer.invoke`. The renderer never gets `ipcRenderer` itself.

| Channel group | Examples |
|---|---|
| `source:` | load a magnet, hash or `.torrent` URL; open a local `.torrent` file |
| `search:` / `explore:` | search, load more results, open a result, list and browse charts |
| `providers:` / `plugins:` | list sources, save Torznab indexers, install plugins from a repository, set plugin options, test |
| `torrent:` | details, save the `.torrent`, copy the magnet |
| `library:` / `sharing:` | saved albums, keep and remove, sharing settings |
| `ratings:` / `playlists:` | likes and dislikes, playlist CRUD |
| `history:` / `home:` | record plays, home shelves |
| `presence:` | Discord status |
| `backup:` | export and import |
| `update:` | state, check, install, open the release page |
| `ui:` | window zoom and title-bar colours |

Two events are pushed from main to renderer: `torrent:stats` (every second) and `update:state`.

A second preload, `src/preload/plugin-host.ts`, exposes `window.chomusukeHost` to the hidden plugin pages only.

## IPC handlers

`src/main/ipc/` has one module per area (providers, sources, search, torrent, library, ratings, playlists, home,
presence, backup, update, window). Each exports `register(deps)`, where `deps` (`IpcDeps`) holds the shared objects:
the torrent engine, provider registry, settings and the stores.

Rules every handler follows (`ipc/guard.ts`):

- **Trusted sender.** The first line is `assertTrustedSender(event)`: it throws unless the call came from the main
  window's main frame.
- **Validate everything.** Info hashes must match `/^[a-f0-9]{40}$/`, queries are capped at 200 characters, file names
  are sanitised, colours must be `#rrggbb`.
- **Safe errors.** Only `SourceError` messages reach the UI. Any other failure becomes a generic message.
- **Song details come from the engine.** For ratings and playlists the renderer sends only an info hash and a track key;
  main looks up the title and artist from the loaded torrent.

## Discord presence

`discord.ts` uses `@xhayper/discord-rpc` to show *Listening to Chomusuke* with the song, artist, album, a progress bar
and a "Get Chomusuke" button. Updates are debounced by 1.5 seconds, a paused song clears the status, and it retries every
30 seconds while Discord is not running. A cover that only exists as a localhost URL is replaced by a public cover found
through the iTunes Search API. It is switched with *Discord status* in Settings.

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
| `<os temp>/chomusuke-cache/<uuid>/` | Streamed pieces of this session, wiped on launch and quit |

All JSON stores share one writer (`json-file.ts`): write to `<file>.tmp` with mode 0600, copy the old file to `.bak`, then
rename. A damaged file is renamed `<file>.corrupt-<timestamp>` and the `.bak` is used instead. Every file carries
`version: 1`.

The renderer keeps only interface settings in `localStorage` (volume, appearance, sidebar state, chart regions).
Appearance is carried between computers by the backup file.

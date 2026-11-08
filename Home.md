# Chomusuke wiki

Chomusuke is an Electron desktop music player that streams audio straight from torrents. The
[README](https://github.com/notKvS/chomusuke#readme) lists what it can do for listeners. This wiki explains how it is
built.

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | The big picture: processes, components, what happens when you press play, repository layout |
| [Main Process](Main-Process) | Startup and quit sequence, windows, the preload bridge, IPC, files on disk |
| [Torrent Engine and Streaming](Torrent-Engine-and-Streaming) | WebTorrent setup, loading torrents safely, the loopback stream server, sharing |
| [Library and Data](Library-and-Data) | Albums and tracks, saved albums, ratings, playlists, history, Home shelves, backup |
| [Plugins and Providers](Plugins-and-Providers) | Where music comes from: providers, plugins, charts, the plugin sandbox |
| [Security Model](Security-Model) | The trust boundaries and what protects each one |
| [Renderer](Renderer) | The React app: navigation, state, the player, queue, theming |
| [Build, Test and Release](Build-Test-and-Release) | Tooling, development setup, CI, releases, auto-update |

# Chomusuke wiki

Chomusuke is a music player that plays from a myriad of sources, and can also stream straight from torrents. It runs
on the desktop (Electron) and on Android (Tauri), and both apps share one core. The [README](https://github.com/notKvS/chomusuke#readme) lists what it can do
for listeners. This wiki explains how it is built.

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | The big picture: both apps and the shared core, processes, components, what happens when you press play, repository layout |
| [Main Process](Main-Process) | Desktop: startup and quit sequence, windows, the preload bridge, IPC, logs and crashes, files on disk |
| [Torrent Engine and Streaming](Torrent-Engine-and-Streaming) | WebTorrent setup, loading torrents safely, the loopback stream server, sharing |
| [Library and Data](Library-and-Data) | Albums and tracks, saved albums, ratings, playlists, history, Home shelves, backup |
| [Plugins and Providers](Plugins-and-Providers) | Where music comes from: providers, plugins, charts, the plugin sandbox |
| [Security Model](Security-Model) | The trust boundaries and what protects each one |
| [Renderer](Renderer) | The React app: navigation, state, the player, queue, theming, and what the phone shares |
| [Android App](Android-App) | The phone app: Tauri shell, phone UI, Rust torrent engine, native playback, what is not there yet |
| [Build, Test and Release](Build-Test-and-Release) | Tooling, development setup, the mobile scripts, CI, releases (desktop and Android), auto-update |

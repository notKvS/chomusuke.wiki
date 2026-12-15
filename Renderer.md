# Renderer

The interface is a React 19 app in `src/renderer/src/`. On the desktop it has no network access and no Node: it talks to
the main process only through `window.chomusuke` (see [Main Process](Main-Process)).

The Android app reuses most of it. The hooks, the pages (`PageContent`), the theme code and the global styles are shared;
only the shell that lays them out differs (`mobile/ui/MobileApp.tsx`, see [Android App](Android-App)).

## Structure

- `main.tsx` imports `global-styles.ts` first (fonts and the cascade-layer order, shared with the phone entry), applies the
  saved theme **before first paint** (no colour flash), then renders `<App/>`.
- `useShell.ts` is the wiring both shells share. It creates the player with its queue and radio, ratings, playlists,
  navigation, the album loader and searches, and the actions the pages call (`submitSearch`, `playSong`, `goSettings`…).
  `useShell(setToast, createAudio?)` takes an optional audio factory.
- `App.tsx` is the desktop shell. It calls `useShell`, adds the desktop layout (appearance, sidebar state, the lyrics panel)
  and passes the results down as props to `TopBar`, `Sidebar`, `PageContent`, `PlayerBar`, a toast, the update
  prompt, the particles layer and a one-time splash.
- Space toggles play/pause unless a text field or button has focus.
- Renderer-side persistence is `localStorage` only (volume, appearance, background image, sidebar state, chart regions).
  Everything else, such as library, playlists, ratings and history, is owned by main.

## State

There is no Redux, Zustand or global store. State lives in custom hooks (`usePlayer`, `useQueue`, `useRadio`, `useRatings`,
`usePlaylists`, `useLibrary`, `useNavigation`, `useSearches`, `useAlbumLoader`, `useNowPlaying`, `usePlayHistory`,
`useLyrics`, `useUpdate`…); `useShell` calls most of them. Their return types are exported and used as props. The only React context is the one that lets any artist
name start a search.

## Navigation

`navigation.ts` is pure and unit-tested; `useNavigation.ts` is the hook around it.

- `Page` is a union: `home`, `search`, `explore`, `settings` (appearance, charts, plugins, sharing, backup, updates),
  `saved`, `library`, `liked`, `playlist`, `album`. `library` is the phone's Library tab: the phone shell draws it, and
  `PageContent` renders nothing for it.
- `Overlay` (`loading` or `error` with retry) covers the page while an album loads and is not part of history.
- History behaves like a browser: push, back, forward, at most 50 entries, pushing the same page does nothing.
- Back and forward on mouse buttons 3 and 4 and Alt+Left/Right. Each page restores its scroll position.
- A request token makes sure a slow album load that was superseded is discarded.
- `PageContent.tsx` is a `switch` over the view kind.

## One box for links and search

`source.ts` `looksLikeSource`: a magnet, a 40-hex info hash or an http(s) URL goes to `loadSource`. Anything else is a
search.

## Album loading (`useAlbumLoader.ts`)

Loads albums from a source, search result, local file or the library. It shows the overlay, then navigates to the album
or shows the error with retry. It remembers which source or result maps to which info hash so reopening is instant.
Chart songs autoplay the matched track. `useLoadedAlbums` holds this session's albums (the sidebar list and Home's
*Listen again*).

## Player (`usePlayer.ts`)

- One audio output, `preload='auto'`, whose `src` is the track's local stream URL. The output is an `AudioOutput` (the
  subset of `HTMLAudioElement` the player uses, plus an optional `describe(meta)` for lock-screen text). It is an `Audio`
  element on the desktop and a native player on the phone, passed in as `createAudio`. Volume persists and defaults to 0.8.
- It follows the element's events for playing, buffering, time, duration and buffered range, and keeps a per-track
  duration map.
- Previous restarts the track when more than 3 seconds have played.
- A watchdog toasts "stuck" after 30 seconds of buffering with no progress.
- **Media Session API** supplies play, pause, next, previous and seek handlers and the track metadata. That is what gives
  OS media keys and the Windows media flyout. It is skipped when the WebView has none (Android's), where the native
  player shows the controls instead.
- A disliked track is skipped on auto-advance and on Next, but never when the user picks it directly.
- `PlayerBar` paints the progress bar every frame by writing a CSS variable, so React does not re-render each frame.

## Queue (`queue.ts`, `useQueue.ts`)

A queue is `{label, playlistId?, items: SongRef[], position}`, used for playlists and *Liked songs*, which span many
torrents. For each position the hook loads that item's torrent in the background (no page change), plays only that
song and adds the album to the sidebar; a song that fails to load is skipped with a toast. Opening an album page clears
the queue. `shuffle` is Fisher–Yates; `stepQueue` and `queueEdges` are pure.

## Lyrics and radio

- The lyrics panel (`LyricsPanel.tsx`, `useLyrics.ts`) asks `getLyrics` for the playing song while it is open. The answer
  comes from LRCLIB; when it has timestamps the active line follows playback.
- `useRadio.ts` keeps music going when an album or a queue ends: it asks for songs by similar artists (`getRadioSongs`),
  plays the first it can open, and adds that album to the sidebar. It is on unless turned off in Settings → Sharing.

## Pages

| Page | Notes |
|---|---|
| Home | Time-of-day greeting, the Chomu mascot, *Listen again*, shelves from `home:shelves` |
| Search | Songs first, then one section per provider, *Load more*; the last 20 searches are cached |
| Explore | Chart picker with a country or language selector per chart |
| Album | Tracks, rating buttons, torrent panel (details every 2 s), *Save offline* |
| Saved albums | Library entries merged with live transfer data (polled every 2 s) |
| Liked / Playlist | Play, shuffle, rename, reorder, delete |
| Settings | Tabs in `components/settings/`: Appearance, Charts and Plugins (`SourcesSettings`), Sharing, Backup, Updates; `PluginSetupDialog` asks for options such as a RuTracker login |

## Theming

- `theme/appearance.ts` is pure. The `Appearance` model covers mode (dark, light, AMOLED), accent colours, tint,
  background (aurora, mesh, starfield, gradient, solid, image), blur, dim, surface (classic, glass, frosted, solid,
  outline), button shape and style, radius, font, interface size (80-130%), glow, particles, mascot motion and splash.
  It has ten presets (Night Violet is the default), `sanitizeAppearance` for saved or imported values, and
  `randomAppearance`.
- `theme/dom.ts` writes the computed tokens as CSS variables and `data-*` attributes on `<html>`, persists them, and
  downsizes a custom background image (at most 1920x1200, JPEG, 40 MB input cap).
- `theme/imagePalette.ts` can pick colours from the user's picture using `@material/material-color-utilities`
  (quantise, score, then build accent colours at a tone suited to the mode). Greyscale images are rejected.
- `theme/useAppearance.ts` applies the theme and tells main the zoom factor (clamped 0.8-1.3) and the title-bar colours.
- CSS uses cascade layers: `tokens, base, layout, components, theme, motion`. Colours used with transparency are stored as
  `r g b` channels (`--accent-rgb`). `motion.css`, the last layer, switches off particles and mascot animation under
  `prefers-reduced-motion`.
- Particles (sakura, snow, leaves, bubbles, embers, notes, fireflies, sparkles) are deterministic and animate only
  transform and opacity.

## Plugin host page

`plugin-host.html` and `src/plugin-host.ts` are the renderer-side half of the plugin sandbox, described in
[Plugins and Providers](Plugins-and-Providers). They are a separate page and share no code with the app UI.

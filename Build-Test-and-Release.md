# Build, Test and Release

## Development setup

```
npm ci            # lifecycle scripts are disabled by .npmrc
npm run setup     # downloads the Electron binary and node-datachannel's prebuilt N-API binary
npm run dev       # builds the plugins, then runs electron-vite with hot reload
npm test
npm run lint      # npm run fix to autofix
npm run typecheck
npm run check:core # builds src/core for a browser, to catch Node-only imports
npm run dist:dir  # unpacked app in release/;  npm run dist builds the installer for this OS
```

The Android app has its own commands (`mobile:ui`, `mobile:dev`, `mobile:android`); see [Android App](Android-App#run-and-build).

`.npmrc` sets `ignore-scripts=true` (a stray preinstall in a dependency), which is why `npm run setup` is needed. Node 24
is used in CI; TypeScript files run directly under Node's type stripping, so `plugins/build.ts` and the tests need no
loader.

### Scripts

| Script | What it does |
|---|---|
| `dev` | `build:plugins`, then `electron-vite dev` |
| `build` | `build:plugins`, then `electron-vite build` |
| `start` | `build:plugins`, then `electron-vite preview` |
| `build:plugins` | Bundles every `plugins/src/*.ts` into `plugins/dist/` |
| `typecheck` | `tsc --noEmit` for the node, web, plugins, core and mobile projects |
| `check:core` | `scripts/check-core.ts`: bundles every non-test file in `src/core` for a browser with esbuild, so a Node-only import fails |
| `test` | `node --test "src/**/*.test.ts" "plugins/test/*.test.ts" "mobile/ui/**/*.test.ts"` |
| `lint`, `fix`, `format` | Biome check, check with autofix, format |
| `dist`, `dist:dir` | `build`, then electron-builder (full, or unpacked) |
| `mobile:ui` | `vite build --config mobile/vite.config.ts`: the phone page into `mobile/dist` |
| `mobile:dev` | `tauri dev --features fixture`: the phone shell in a desktop window, with the offline fixture album |
| `mobile:android` | `tauri android dev --features fixture`: the app on a device or emulator, with the offline fixture album |
| `tauri` | The Tauri CLI, for example `npx tauri android build --apk --debug` |

## Build layout

`electron.vite.config.ts` (electron-vite 5, Vite 7) has three targets:

| Target | Output | Notes |
|---|---|---|
| main | `out/main/index.js` | |
| preload | `out/preload/index.cjs`, `plugin-host.cjs` | CommonJS, because sandboxed preloads must be |
| renderer | `out/renderer/` with `index.html` and `plugin-host.html` | `assetsInlineLimit: 0` keeps fonts and images as files, because the CSP forbids `data:` fonts |

The phone page has its own Vite config, `mobile/vite.config.ts`: root `mobile/ui`, output `mobile/dist`, with
`assetsInlineLimit: 0` for the same CSP reason. Tauri bundles that folder (`mobile/src-tauri/tauri.conf.json`). The Rust
side is a separate Cargo project in `mobile/src-tauri`, built by the Tauri CLI and Gradle, not by npm.

TypeScript is split into projects with no emit (Vite does the bundling):

| Project | Covers |
|---|---|
| `tsconfig.node.json` | Main, preload, core, shared, scripts, plugin build, tests, `mobile/vite.config.ts` and the mobile tests. Node types |
| `tsconfig.web.json` | Renderer and shared. DOM lib, JSX |
| `tsconfig.plugins.json` | Plugin sources. WebWorker lib, no DOM or Node types |
| `tsconfig.core.json` | `src/core` and `src/shared` only, with no Node types and no test files, so Node-only code in core fails to compile |
| `tsconfig.mobile.json` | `mobile/ui`, the renderer, core and shared, DOM lib, JSX |

All are `strict` with `verbatimModuleSyntax`.

Biome is the only linter and formatter: 2-space indent, width 120, single quotes, no semicolons, no trailing commas, import
organising on, CSS included. One extra rule applies to `src/core` (tests excepted): `noRestrictedImports` forbids
`node:*`, `electron`, `electron-*`, `webtorrent` and `**/main/**`, because core also runs in the phone's WebView.

## Tests

The built-in `node:test` runner with `node:assert/strict`: no Jest or Vitest. About 58 test files, all on pure logic (no
component tests).

- **Renderer:** navigation, queue, playback time, torrent stats, theme maths and presets, image palette.
- **Core** (`src/core`, the largest group): library, torrent albums, ratings, playlists, history, home, similar songs,
  lyrics, source parsing, net and magnet sanitising, range parsing, paths, hashing, the platform seam, the JSON store,
  backup, HTTP, cookie jar, headers, manifests, plugin provider, registry, settings, Internet Archive, Torznab, chart
  matching, covers, the song resolver, and the API modules in `src/core/api/`.
- **Main:** seeding, the stream server, the HTTP source for stream plugins, update mode, Discord, logging, crash info and
  the Node platform.
- **Plugins:** bundled manifests, the tracker parsers, the chart parsers and the stream plugins.
- **Mobile** (`mobile/ui`): the native audio object, the secret box and the phone's torrent source.
- **Rust** (`mobile/src-tauri`): range parsing, media types, add errors, token comparison, and with `--features fixture` an
  end-to-end test of the engine and stream server against an offline seeder. Run with `cargo test` in that folder. They
  are not part of `npm test` or CI.

## Packaging (`electron-builder.yml`)

| Platform | Targets |
|---|---|
| Windows | NSIS installer (per-user, not one-click) and zip, x64 |
| macOS | dmg and zip, unsigned (`identity: null`) |
| Linux | AppImage and deb, x64 |
| Android | Not packaged here: Tauri builds the APK (see [Android App](Android-App#releases)) |

Artifacts are named `${productName}-${version}-${os}-${arch}.${ext}`. The app id is `com.chomusuke.app`, `asar` is on and
`npmRebuild` is off, because `node-datachannel` ships a prebuilt binary. `publish: github` only generates the update
metadata files; electron-builder never uploads anything itself.

## CI and releases (`.github/workflows/release.yml`)

One workflow, on every push to `master` or on manual dispatch (`bump`: auto, patch, minor, major, plus an optional exact
`version`). It builds the desktop installers and a signed Android APK. CI does not run `check:core` or the Rust tests.

```mermaid
flowchart LR
  check["check: lint, typecheck, test"] --> version["version: next semver"]
  version --> build["build: Windows, macOS, Linux"]
  version --> android["android: signed arm64 APK"]
  build --> release["release: tag, notes, upload"]
  android --> release
```

1. **check** runs `npm ci`, lint, typecheck and tests. Typecheck includes the core and mobile projects, and tests include
   `mobile/ui`.
2. **version** finds the last `vX.Y.Z` tag. In auto mode `semantic-release --dry-run` decides the next version; a manual
   bump or exact version is validated with `semver`. It stops if there is nothing to release.
3. **build** runs on three operating systems: `npm ci`, `npm run setup`, `npm run build`, then
   `electron-builder --publish never` with the version injected and code signing disabled.
4. **android** runs on Ubuntu next to **build**: Node, JDK 17, Rust with the `aarch64-linux-android` target, and the
   runner's Android SDK and NDK. It decodes the signing keystore from the repository secrets, runs
   `tauri android build --apk --target aarch64` with the release version, and uploads
   `Chomusuke-<version>-android-arm64.apk`. See [Android App](Android-App#releases).
5. **release** downloads all artifacts and either runs `semantic-release` (auto) or `gh release create` (manual).

Release notes come from Conventional Commits (with gitmoji after the type, e.g. `feat: :sparkles: …`). A breaking change
bumps major, `feat` bumps minor, and `fix`, `perf`, `refactor`, `style`, `chore`, `ci`, `build`, `docs` and `test` bump
patch. Notes sections: Features, Fixes, Performance, Under the hood, Docs.

## Auto-update (`updater.ts`, `update-mode.ts`)

`electron-updater` reads the GitHub release. The mode depends on how the app was installed:

| Install | Mode | Behaviour |
|---|---|---|
| Not packaged (running from source) | off | |
| Windows installer (NSIS) | auto | Downloads in the background, prompts to restart |
| Windows zip | notify | Links to the release page |
| Linux AppImage | auto | As the installer |
| Linux deb | notify | Links to the release page |
| macOS | notify | Builds are unsigned, so they cannot update themselves |

A check runs at launch and every 6 hours. States are `off`, `idle`, `checking`, `up-to-date`, `available`,
`downloading`, `ready` and `error`, pushed to the renderer on `update:state`. "Restart now" runs the normal quit sequence
first (see [Main Process](Main-Process)), then installs the update. The renderer shows a banner for `ready` and
`available` (dismissible until the next launch), and Settings → Updates has the version and a manual check.

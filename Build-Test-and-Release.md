# Build, Test and Release

## Development setup

```
npm ci            # lifecycle scripts are disabled by .npmrc
npm run setup     # downloads the Electron binary and node-datachannel's prebuilt N-API binary
npm run dev       # builds the plugins, then runs electron-vite with hot reload
npm test
npm run lint      # npm run fix to autofix
npm run typecheck
npm run dist:dir  # unpacked app in release/;  npm run dist builds the installer for this OS
```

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
| `typecheck` | `tsc --noEmit` for the node, web and plugins projects |
| `test` | `node --test "src/**/*.test.ts" "plugins/test/*.test.ts"` |
| `lint`, `fix`, `format` | Biome check, check with autofix, format |
| `dist`, `dist:dir` | `build`, then electron-builder (full, or unpacked) |

## Build layout

`electron.vite.config.ts` (electron-vite 5, Vite 7) has three targets:

| Target | Output | Notes |
|---|---|---|
| main | `out/main/index.js` | |
| preload | `out/preload/index.cjs`, `plugin-host.cjs` | CommonJS, because sandboxed preloads must be |
| renderer | `out/renderer/` with `index.html` and `plugin-host.html` | `assetsInlineLimit: 0` keeps fonts and images as files, because the CSP forbids `data:` fonts |

TypeScript is split into projects with no emit (Vite does the bundling): `tsconfig.node.json` (main, preload, shared,
plugin build, tests), `tsconfig.web.json` (renderer and shared, DOM lib, JSX) and `tsconfig.plugins.json` (plugin sources,
WebWorker lib, no DOM or Node types). All are `strict` with `verbatimModuleSyntax`.

Biome is the only linter and formatter: 2-space indent, width 120, single quotes, no semicolons, no trailing commas, import
organising on, CSS included.

## Tests

The built-in `node:test` runner with `node:assert/strict`: no Jest or Vitest. About 28 test files, all on pure logic (no
component tests).

- **Renderer:** navigation, queue, theme maths and presets, image palette.
- **Main:** library, seeding, ratings, playlists, history, home, source parsing, net and magnet sanitising, range
  parsing, the stream server, update mode, Discord, JSON store, cookie jar, manifests, plugin provider, registry,
  settings, Internet Archive, Torznab, chart matching, covers.
- **Plugins:** bundled manifests, the tracker parsers and the chart parsers.

## Packaging (`electron-builder.yml`)

| Platform | Targets |
|---|---|
| Windows | NSIS installer (per-user, not one-click) and zip, x64 |
| macOS | dmg and zip, unsigned (`identity: null`) |
| Linux | AppImage and deb, x64 |

Artifacts are named `${productName}-${version}-${os}-${arch}.${ext}`. The app id is `com.chomusuke.app`, `asar` is on and
`npmRebuild` is off, because `node-datachannel` ships a prebuilt binary. `publish: github` only generates the update
metadata files; electron-builder never uploads anything itself.

## CI and releases (`.github/workflows/release.yml`)

One workflow, on every push to `master` or on manual dispatch (`bump`: auto, patch, minor, major, plus an optional exact
`version`).

```mermaid
flowchart LR
  check["check: lint, typecheck, test"] --> version["version: next semver"]
  version --> build["build: Windows, macOS, Linux"]
  build --> release["release: tag, notes, upload"]
```

1. **check** runs `npm ci`, lint, typecheck and tests.
2. **version** finds the last `vX.Y.Z` tag. In auto mode `semantic-release --dry-run` decides the next version; a manual
   bump or exact version is validated with `semver`. It stops if there is nothing to release.
3. **build** runs on three operating systems: `npm ci`, `npm run setup`, `npm run build`, then
   `electron-builder --publish never` with the version injected and code signing disabled.
4. **release** downloads all artifacts and either runs `semantic-release` (auto) or `gh release create` (manual).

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

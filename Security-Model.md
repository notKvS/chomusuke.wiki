# Security Model

Chomusuke opens links, plugins and torrents written by strangers, so each boundary is checked on its own.

```mermaid
flowchart TB
  Net["Internet: sites, indexers, torrents, peers"]
  Plugin["Plugin code (Web Worker)"]
  Main["Main process"]
  Renderer["Renderer (UI)"]
  Net -- "untrusted data" --> Main
  Plugin -- "untrusted results" --> Main
  Renderer -- "untrusted requests" --> Main
  Main -- "validated, opaque data" --> Renderer
```

| Boundary | Threat | Protection |
|---|---|---|
| Renderer → main | A compromised UI asks main to do something harmful | Sandbox and context isolation; narrow preload wrappers (no `ipcRenderer`); `assertTrustedSender` on every handler; all input validated again in main; opaque result ids so the UI never holds real URLs or magnets; secrets never sent to the UI |
| Renderer itself | Remote content, popups, navigation | CSP `default-src 'self'`, `connect-src 'self'` (no network from the UI), media only from `127.0.0.1`, images from a short list of cover hosts; popups denied, navigation blocked, `<webview>` disabled, all permissions denied |
| Plugin → main | A malicious or buggy plugin | Own sandboxed window; `fetch` limited to declared hosts, https and no ports; reply size cap; timeouts; every returned field re-validated; magnets and `.torrent` files stripped of private endpoints; code hash checked at load |
| Plugin repository | A tampered index or code | https only (plain http only for a private network, same origin); size caps; manifests validated; hosts must be declared and are fixed once installed |
| Torrent metadata | Hostile names and sizes | Store folders chosen by the app, paths resolved inside the store, caps on files, tracks and piece length, only audio and the cover are servable, MIME types fixed by extension |
| Magnets and `.torrent` from third parties | Pointing the client at the user's own network | Peer addresses (`x.pe`) dropped, `xs`/`as` stripped, only public trackers and https web seeds kept, private hosts recognised by `isPrivateHost` |
| Local stream server | Another local program or web page reading the music | Loopback only, per-launch random token, exact `Host` check against DNS rebinding, GET and HEAD only, `nosniff`, restrictive CSP. The phone's Rust server has the same token and `Host` rules, serves only media files by extension, and sets the same headers |
| Credentials | API keys and plugin passwords at rest | Desktop: encrypted with Electron `safeStorage`; no plaintext fallback; decrypted only in main. Phone: AES-256-GCM under a data key sealed by a non-exportable Android Keystore key; without the key the phone refuses to store secrets |
| Phone page → native code | A bug or injected script in the phone's page reaching Rust, Kotlin or the disk | Tauri capability list (`mobile/src-tauri/capabilities/default.json`) names every command the page may call; `fs` is scoped to `$APPDATA/core`; the page's own CSP (`connect-src 'self' ipc: http://ipc.localhost`) allows no other network origin; release builds allow plain http only to `127.0.0.1` |
| HTTP from main | SSRF, huge downloads, downgrade | https only, manual redirects (5 hops) with a host check each hop, byte caps, timeouts |
| XML | Entity expansion | DOCTYPE and ENTITY rejected in Torznab responses |
| Files on disk | Torn writes and corruption | Atomic temp-file-and-rename writes with a `.bak`, mode 0600, damaged files set aside. The same code writes them on both apps (`src/core/json-file.ts`) |
| Sharing | Uploading when the user did not want it | No UPnP or NAT-PMP; choke-all when sharing is off; upload limit; one switch in Settings |

Everything under `src/core` (validation, input caps, sanitising, the HTTP policy) is shared, so the checks listed above
for magnets, `.torrent` files, plugin output and HTTP apply on the phone as well. The renderer, preload and plugin-sandbox
rows are desktop-only: the phone page calls core directly, with no IPC boundary, and has no plugins.

Known limits:

- `isPrivateHost` checks the hostname text. It does not resolve DNS, so a declared host that resolves to a LAN address is not
  blocked.
- macOS and Windows zip builds are unsigned (see [Build, Test and Release](Build-Test-and-Release)).
- On the phone, the `http` plugin's scope allows any `https://` and `http://` URL (`https://*:*`, `http://*:*`). What limits
  core's requests is core's own policy (https only, size caps, host checks), not the capability.
- Debug builds of the Android app allow plain http to any host; release builds only to `127.0.0.1`.

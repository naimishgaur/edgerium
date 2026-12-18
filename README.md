# Edgerium

**Best of Edge + Chromium — a browser made to order for macOS.**

![Edgerium](edgerium-screenshot.png)

Edgerium is a personal browser shell: a native Swift + WKWebView macOS app with its own proxy server embedded inside, combining Microsoft Edge features with Chromium features (plus fixes neither has). No telemetry, no accounts, all state on your Mac.

## Quick start

### Native app (recommended)

Requires macOS 14+ and the Xcode Command Line Tools (`swiftc`).

```sh
./build-edgerium-app.sh   # builds Edgerium.app → ~/Applications/Edgerium.app
open ~/Applications/Edgerium.app
```

Double-click it in Finder/Spotlight like any app. Quit and rebuild after editing the web files.

### Browser mode

Run the same UI in any browser instead (needs [Bun](https://bun.sh)):

```sh
bun edgerium-proxy.ts      # proxy + static server on :43210
# open http://127.0.0.1:43210/edgerium.html
```

Without the proxy the UI still works on internal pages (`edgerium://newtab`, `flags`, `extensions`, `tasks`…); external sites need the proxy because Chrome/Edge refuse most sites in iframes (X-Frame-Options/CSP). The proxy strips those headers and injects a bridge that syncs title/text and intercepts link clicks (⇧ = split-right, ⌘ = new tab).

## Host any website / HTML code

Three ways, all served by Edgerium's built-in server on this Mac (localhost only):

1. **Paste HTML code** — open `edgerium://host` (⋯ menu → *Host a website / HTML code*, or `Ctrl+K` → *Host*), paste code (or *Load .html file*), name it, **Publish & open**. Live instantly at `http://127.0.0.1:43210/hosted/<name>/`, saved to `~/Library/Application Support/Edgerium/hosted/<name>/index.html`.
2. **Host an HTML file** — app menu **File ▸ Host an HTML File…** (`⇧⌘H`).
3. **Host a whole website folder** — **File ▸ Host a Website Folder…** (`⇧⌘O`): pick any folder (`index.html` + css/js/images); served at `/hosted-root/` with correct MIME types and directory listings. Path traversal (`../`) is blocked. The chosen folder persists across launches.

## Features

**Edge ◆** — vertical tabs, split screen (drag divider), sleeping tabs, Efficiency mode, Workspaces, right sidebar (Copilot / Collections / Drop / History / Downloads), Immersive Reader (themes, line focus, grammar, read-aloud), Web Capture, bookmarks bar, Discover feed on new tab.

**Chromium ▲** — omnibox with calculator/unit conversion + bangs (`!yt`, `!gh`, `!wiki`), tab groups, tab search `Ctrl+Shift+A`, command palette `Ctrl+K`, DevTools dock `F12` (Elements/Console/Network/Performance/Memory), task manager `Shift+Esc`, `edgerium://flags`, extensions page, full keyboard shortcuts (`edgerium://shortcuts`).

**Edgerium-only** — privacy shield (ads/trackers blocked, per-site dark mode), YouTube Shorts blocker, zero telemetry, all state in `localStorage` (`edgerium_state_v1`). Reset anytime: Settings → Reset Edgerium.

See [EDGERIUM.md](EDGERIUM.md) for the full feature list.

## Project structure

| File | Purpose |
|---|---|
| `native/EdgeriumApp.swift` | Native macOS app: window, WKWebView shell, embedded proxy (:43210) |
| `edgerium.html` | Browser shell UI |
| `edgerium-styles.css` | Shell styles |
| `edgerium-data.js` | Seed data / saved state |
| `edgerium-pages.js` | Internal pages (`edgerium://*`) |
| `edgerium-extras.js` | Sidebar, reader, DevTools, palette |
| `edgerium-app.js` | Tabs, omnibox, navigation |
| `edgerium-proxy.ts` | Bun proxy + static/hosting server (browser mode) |
| `build-edgerium-app.sh` | Builds and installs `Edgerium.app` |
| `edgerium-screenshot.png` | Screenshot / app-icon source |

DevTools REPL: `edgerium.tabs()`.

## Privacy

Everything stays on your Mac: state in `localStorage`, proxy bound to localhost, no telemetry or analytics.

## License

All rights reserved © 2026 Naimish Gaur.

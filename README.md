# FluentNotepad

A native Notepad-style editor with built-in Markdown preview — two builds
from one repo, same features on both platforms.

![Markdown preview, Windows dark theme](windows/screenshot-dark.png)
![Markdown preview, macOS dark theme](macos/screenshot.png)

## Features (both platforms)

Same intents on both platforms — see the parity checklist in [AGENTS.md](AGENTS.md).

## Requirements

- Windows 10 1809+ (Mica on Windows 11) + WebView2 evergreen (preinstalled on Windows 11). To build: .NET 8 SDK.
- macOS 14+, Apple Silicon. To build: Swift 6 toolchain.

## Download

The repo contains sources only (builds and setups are **not** versioned). Same
version number = same features on both platforms (see Changelogs below).

- **Windows**: [Releases](../../releases) page → `FluentNotepad-Setup-2.10.14-win-x64.exe` (per-machine install in Program Files, optional file associations)
- **macOS**: [Releases](../../releases) page → `FluentNotepad.dmg` from a `macos-vX.Y.Z` release → drag `FluentNotepad.app` into Applications. First launch: right-click → Open (ad-hoc signature).

Or build it yourself: see `windows/AGENTS.md` (Build/run) and `macos/AGENTS.md` (Build/run).

## Changelog

Windows is at `2.10.14`, macOS at `2.10.7` (2.10.8–2.10.14 are Windows-only; same intents).

- **2.10.14** (Windows) — Markdown preview no longer fails with an "Invalid parameter" error when a local image makes the HTML exceed the WebView2 `NavigateToString` size cap: large Markdown pages (over 1M characters) are now served from the preview temp file, like the tree previews.

- **2.10.13** (Windows) — The print now follows the preview zoom: zooming from the preview (Ctrl+Plus/Minus, Ctrl+wheel, pinch) drives the app zoom instead of the view-only browser zoom, and printing re-renders at the current size before opening the dialog.

- **2.10.12** (Windows) — `.jsonc` files with comments or trailing commas now show the tree preview instead of an invalid-JSON error; plain `.json` stays strict.

- **2.10.11** (Windows) — Word-wrap off now fully disables wrapping in every preview (Markdown, tree, grid) with horizontal scroll, and the View menu shows its checkmark; Edit/Preview icons are 2x in a rounded group; toolbar buttons are square with centered icons (disabled Save stays flat); invalid files show a rich error page (cause, position, fixes, actions); sample docs moved to `esempio/` with school data.

- **2.10.10** (Windows) — Word wrap now applies to the preview as well: with "A capo automatico" off, paragraphs, tables and grid/tree values no longer break at the window edge (the preview scrolls horizontally); printing still wraps.
Last 5 entries; full history in [CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE).

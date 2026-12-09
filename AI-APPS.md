# AI apps and official installers

These are the AI desktop apps found in `/Applications` on the source Mac. Use the vendor page to download the current macOS build; do not copy old installer binaries between Macs.

| App | Installed on source Mac | Official download page |
| --- | --- | --- |
| ChatGPT | Yes | <https://chatgpt.com/download/> |
| Claude | Yes | <https://claude.com/download> |
| Google Antigravity | Yes | <https://antigravity.google/download> |
| Grok Bot | Yes | <https://x.ai/bot> |
| WorkBuddy AI | Yes | <https://www.workbuddy.ai/> |

## Installer files found in Downloads

Snapshot from 2026-12-09:

| File | Size | Notes |
| --- | ---: | --- |
| `Claude.dmg` | 391 MB | AI app installer; Claude is already installed on the source Mac. Prefer the official download page above for a fresh install. |
| `Homebrew.pkg` | 150 MB | Homebrew installer, not an AI app. |
| `Homebrew (1).pkg` | 150 MB | Duplicate Homebrew installer. |
| `uuyc_4.50.0.pkg` | 88 MB | Package name does not identify an AI app; not included in the setup manifest. |

The installer binaries are not stored in this repository. GitHub repositories are a poor place for large, time-sensitive installers: individual files have size limits and old installers can become stale. The official vendor pages above provide current downloads.

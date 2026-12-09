# Current machine inventory

Captured 2026-12-09. This is a snapshot; versions can change. `Brewfile` is the selected baseline for a new Mac, while this file records what was found here.

## System

- macOS 27.2.1, Apple Silicon (`arm64`)
- Xcode Command Line Tools: `/Library/Developer/CommandLineTools`
- Homebrew 7.0.20 at `/opt/homebrew`; not yet available through the shell's normal `PATH`
- 160 GiB available on `/`

## Homebrew formulae

```text
abseil 20260817.0
ada-url 4.1.1_1
brotli 1.2.1
c-ares 1.34.9
ca-certificates 2026-12-03
dav1d 1.5.5
ffmpeg 9.1
fmt 12.2.1
hdrhistogram_c 0.12.1
icu4c@79 79.1
lame 4.0
libffi 3.8.3
libnghttp2 1.71.0
libuv 1.53.0
libvmaf 3.2.1
libvpx 1.17.0
llhttp 9.5.0
lz4 1.11.1
merve 1.2.2_6
mpg123 1.34.1
nbytes 0.1.5
node 26.14.0_2
openssl@4 4.1.1
opus 1.6.1
readline 8.3.6
sdl2-compat 2.32.74
sdl3 3.4.22
simdjson 5.4.1
simdutf 9.5.1
svt-av1 4.3.0
uvwasi 0.0.23
x264 r3222
x265 4.3
xz 5.8.5
zstd 1.6.0
```

These include dependencies; the Brewfile lists direct packages only.

## Applications

System `/Applications`: Antigravity, Baidu Netdisk, CapCut, ChatGPT, Claude, Google Chrome, Grok Bot, Safari, Telegram, UURemote, WeChat, WhatsApp, WorkBuddy AI.

User `~/Applications`: Audacity 4, HandBrake, iTerm, Notion, OBS, Obsidian, Typora, Visual Studio Code.

Homebrew casks found: Audacity 4.0.2, HandBrake 1.11.2, Notion 7.46.1, OBS 33.0.3, Obsidian 1.15.1, Typora 1.14.18.

## VS Code extensions

```text
dbaeumer.vscode-eslint 3.0.34
eamodio.gitlens 19.7.0
esbenp.prettier-vscode 12.4.0
ms-ceintl.vscode-language-pack-zh-hans 1.148.2026120321
ms-python.debugpy 2026.6.0
ms-python.python 2026.10.0
ms-python.vscode-pylance 2026.4.1
ms-python.vscode-python-envs 1.46.0
```

## Other tools and scripts

- `git` 2.54.0 is Apple's system Git.
- `node -v` resolves to 24.22.3 from the ChatGPT app; Homebrew Node 26.14.0_2 is also installed. Load Homebrew's shell environment to prefer Homebrew tools.
- Python resolves to system Python 3.9.6. No user-installed pip packages were listed.
- Global npm listing showed npm 11.21.3 only.
- `~/scripts` and `~/bin` were absent. `~/Library/Services` contains `Claude - ask.workflow`, `Claude - codeHere.workflow`, and `Claude - send.workflow`.
- macOS Shortcuts exists; `shortcuts list` could not communicate with its helper application.
- `gh` was not installed at inventory time.

## Saved installer files

The Downloads folder snapshot and guidance are in `AI-APPS.md`. The only AI-app installer found there was `Claude.dmg` (391 MB); the other files were Homebrew packages and an unidentified `uuyc_4.50.0.pkg`. Large installer binaries are intentionally not uploaded; use the official vendor download pages.

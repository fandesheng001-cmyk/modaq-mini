# Mac setup

Repeatable setup for an Apple Silicon Mac. This repository stores package names and configuration rather than installer binaries; Homebrew fetches current packages when run.

## Install

1. Install Homebrew from [brew.sh](https://brew.sh/) if needed.
2. From this folder in Terminal, run:

   ```sh
   eval "$(/opt/homebrew/bin/brew shellenv)"
   brew bundle --file Brewfile
   ```

3. Once `code` is available, install extensions:

   ```sh
   while IFS= read -r ext; do code --install-extension "$ext"; done < vscode-extensions.txt
   ```

If `code` is not found, open VS Code, press Command+Shift+P, and run **Shell Command: Install 'code' command in PATH**.

The Brewfile contains the requested baseline set. DaVinci Resolve, Typora, and Docker were marked optional and are excluded. `inventory.md` records the current computer separately.

For the AI apps' official download pages and the installer files found locally, see `AI-APPS.md`. For an AI that has local computer access, `INSTALL-PROMPT.md` provides a check-first, install-missing-only setup prompt.

## Python automation

Use a virtual environment rather than changing system Python:

```sh
python3.12 -m venv ~/venvs/auto
source ~/venvs/auto/bin/activate
python -m pip install requests pandas playwright
python -m playwright install
```

See `troubleshooting.md` for issues found on the source Mac.

# Setup notes and known issues

- **Homebrew not on PATH:** `/opt/homebrew/bin/brew` works, but `which brew` returned no result. Add `eval "$(/opt/homebrew/bin/brew shellenv)"` to `~/.zprofile`, then open a new Terminal window. Avoid duplicate lines.
- **GIMP download stalled:** Homebrew printed `Fetching downloads for: gimp` but made no progress or returned a final error before the attempt was stopped. Check network/proxy first. Do not switch mirrors without choosing one.
- **Python version:** default `python3` is macOS Python 3.9.6. The baseline installs `python@3.12`; use a virtual environment for packages rather than changing system Python.
- **VS Code command:** the app and extensions exist, but `code` was not on PATH. Use the Command Palette step in README.
- **GitHub CLI:** `gh` was absent. The Brewfile installs it; run `gh auth login` yourself if you want to connect it to GitHub.
- **Node resolution:** `node` currently resolves to the ChatGPT app's bundled Node.js, although Homebrew Node is installed. Load Homebrew shell environment, then check `which node`.
- **App permissions:** OBS screen recording and Raycast accessibility/control permissions must be granted by the user in System Settings if prompted.

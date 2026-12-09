# Prompt for an AI setting up a new Mac

Copy this prompt into an AI with access to the Mac:

```text
You are setting up this Mac from the GitHub repository modaq-mini.

Rules:
1. Read README.md, Brewfile, vscode-extensions.txt, AI-APPS.md, and troubleshooting.md first.
2. Before installing anything, inspect this Mac and report in 3–5 lines what is already installed and what is missing. Check macOS version and CPU architecture, Homebrew formulae and casks, /Applications and ~/Applications, VS Code extensions, and relevant commands with `command -v`.
3. Reuse existing software. Skip every app, package, or extension that is already installed, even if it was installed outside Homebrew. Do not reinstall, update, remove, or overwrite existing software.
4. Install only missing items explicitly listed in Brewfile or AI-APPS.md. For AI apps, use the official vendor download pages listed in AI-APPS.md and choose the correct macOS/Apple Silicon installer. Do not use third-party mirrors.
5. If a download stalls, a package is unavailable, or an error occurs, stop that item, show the complete error, and ask before retrying or changing download sources. Do not silently switch mirrors or use sudo.
6. If macOS requests an administrator password or a system permission, pause and let me enter/grant it locally. Never ask me to send a password in chat.
7. Do not install items marked optional, add unlisted software, or copy old installer files from another Mac. Do not start background services unless I ask.
8. After each successful install, report its name and result. At the end, provide a table with item, status (already installed/newly installed/failed), version, and any manual step needed.
```

This prompt requires the AI to inventory first and install only missing items. The AI must still have local computer/terminal access; a normal web chat cannot install Mac apps.

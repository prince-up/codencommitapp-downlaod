# CodeNCommit App — Downloads

Installers for the **CodeNCommit** desktop app. Students take their CodeNCommit practice tests in it: secure and full screen.

**Download from the website:** https://codencommit.online/#download

Or take the newest version straight from [Releases](https://github.com/prince-up/codencommitapp-downlaod/releases/latest):

| Computer | File |
|---|---|
| Windows 10 / 11 (64-bit) | `CodeNCommit-Setup-windows.zip` (ZIP password: `123`) |
| macOS (Apple Silicon, M1–M4) | `CodeNCommit-Mac.dmg` |
| Linux (64-bit) | `CodeNCommit-Linux.AppImage`, or `CodeNCommit-Linux.deb` for Ubuntu / Debian |

## After installing

- **macOS:** drag CodeNCommit to Applications, then run once in Terminal:
  `sudo xattr -cr /Applications/CodeNCommit.app`
- **Windows:** if Windows shows "Windows protected your PC", click **More info → Run anyway**.
- **Linux:** `chmod +x CodeNCommit-Linux.AppImage` and run it, or `sudo apt install ./CodeNCommit-Linux.deb`.

## How to use it

1. Open https://codencommit.online in your normal browser and sign in.
2. Open your lab and press **Take Test in CodeNCommit App**.
3. When the browser asks **Open CodeNCommit?**, click **Open**. The test opens in the app.

This repository only holds the installers. They are published here automatically by the CodeNCommit release workflow.

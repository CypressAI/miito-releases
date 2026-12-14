# Miito Desktop — releases

Download artifacts for the Miito desktop app. **This repository holds no source
code** — it exists so the builds can be downloaded without an account, while
the source stays private in `CypressAI/desktop`.

## Download

Latest build: **[Releases](https://github.com/CypressAI/miito-releases/releases/latest)**
· or `brew install --cask cypressai/tap/miito`
· or the [download page](https://cypressai.co/desktop)

Every platform is built from the same commit in one release, and each release
attaches `SHA256SUMS.txt` to check the files against.

| Platform | File |
| --- | --- |
| macOS, Apple Silicon | `Miito-<version>-arm64.dmg` |
| macOS, Intel | `Miito-<version>-x64.dmg` |
| Windows, x64 | `Miito-Setup-<version>-x64.exe` |
| Linux, x64 | `Miito-<version>-amd64.deb` or `Miito-x86_64.AppImage` |
| Linux, arm64 | `Miito-<version>-arm64.deb` or `Miito-arm64.AppImage` |

Linux builds start with 0.1.47.

## First launch

### macOS

The build is ad-hoc signed and not yet notarised, so the first launch needs
**right-click → Open** rather than a double-click. macOS will refuse a
double-click and offer no way past it; the right-click path offers "Open
anyway". You only do this once.

Notarisation is coming; until then this is the trade for shipping early.

### Windows

The installer is not code signed yet, so SmartScreen warns that the publisher
is unrecognised. Choose **More info → Run anyway**. It installs for your user
only, so there is no administrator prompt.

### Linux

Each architecture comes as two packages:

- **.deb**, for Ubuntu, Debian and their derivatives:

  ```bash
  sudo apt install ./Miito-<version>-amd64.deb
  ```

  It adds a launcher entry and the handler for `miito://` links (setup links,
  "Open in desktop app"). When a new version is out the app says so; install
  the new `.deb` the same way.

- **AppImage**, for any other distro. There is no install step, and it updates
  itself:

  ```bash
  chmod +x Miito-x86_64.AppImage && ./Miito-x86_64.AppImage
  ```

  It needs the kernel's FUSE support but not `libfuse2`. Where FUSE is
  unavailable (some containers), run it with `--appimage-extract-and-run`.
  `miito://` links need the `.deb`.

On Ubuntu 23.10 and later, use the `.deb`. Ubuntu's AppArmor policy blocks the
user namespaces Chromium's sandbox needs, so the AppImage runs there without
the sandbox, and says so once. The `.deb` installs an AppArmor profile that
keeps it.

On arm64 the files are `Miito-<version>-arm64.deb` and `Miito-arm64.AppImage`.

## Requirements

- **macOS** 14 Sonoma or later, on Apple Silicon (M1 and newer) or Intel.
- **Windows** 10 (version 1809) or later, on x64.
- **Linux** with glibc 2.34 or newer (Ubuntu 22.04, Debian 12, Fedora 35,
  RHEL 9 or later), on x64 or arm64.

All of them need a Cypress account.

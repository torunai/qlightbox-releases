# QLightBox Releases

Public release binaries and update manifests for [QLightBox](https://github.com/torunai/qlightbox-sync).

QLightBox syncs WLED-powered LED strips with your games in real time — blinkers, brakes, flags, and more light up as you play.

## Downloads

Grab the latest release from the [Releases](https://github.com/torunai/qlightbox-releases/releases/latest) page.

| Platform | File | Notes |
|----------|------|-------|
| Windows | `.exe` | NSIS installer (recommended) |
| Windows | `.msi` | MSI installer |
| macOS (Apple Silicon) | `.dmg` | Disk image |
| macOS (Intel) | `.dmg` | Disk image |
| Linux | `.deb` | Debian/Ubuntu |
| Linux | `.AppImage` | Portable |

## Install notes

- **Windows**: SmartScreen may warn you since the app is not code-signed yet. Click "More info" then "Run anyway".
- **macOS**: If unsigned, run `xattr -cr /Applications/QLightBox.app` after mounting the DMG.
- **Linux AppImage**: `chmod +x` before launching.

## Auto-updates

The app checks this repo for updates via `latest.json` attached to each release. Updates are signed and verified before installation.

## Links

- Source: [torunai/qlightbox-sync](https://github.com/torunai/qlightbox-sync) (private)
- Issues & feedback: [qlightbox-sync/issues](https://github.com/torunai/qlightbox-sync/issues)

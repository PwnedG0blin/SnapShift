# SnapShift — HEIC/HEIF to PNG & JPG for macOS

**Keep HDR. Share with ease.**

![SnapShift — HEIC/HEIF to PNG/JPG](website/snapshift/snapshift-hero.svg)

**1.0.0 Beta 3 · Public Beta — Released · macOS 14+ · Universal · MIT**

[Website](https://pwnedg0blin.pages.dev/) · [All projects](https://github.com/PwnedG0blin) · [Support](https://pwnedg0blin.pages.dev/support)

[Deutsch](README.de.md) · [English](README.en.md) · [Release notes](RELEASE-NOTES.md) · [Changelog](CHANGELOG.md)

## Download

[Download Universal DMG](https://github.com/PwnedG0blin/PwnedG0blin/releases/download/snapshift-v1.0.0-beta.3/SnapShift-1.0.0-beta.3-Mac.dmg) · [Published Beta 3 with source archive and checksums](https://github.com/PwnedG0blin/PwnedG0blin/releases/tag/snapshift-v1.0.0-beta.3)

The original release remains available during the move to this standalone repository. Future releases will appear in [Releases](https://github.com/PwnedG0blin/SnapShift/releases).

## About

SnapShift automatically creates local PNG/JPG sharing copies of new HEIC/HEIF images directly on your Mac desktop. Your HDR original remains unchanged.

- Native Desktop Folder Actions, no periodic polling.
- PNG for text, interfaces or uncertain content; optional JPG for clearly detailed images with no detected text and at least 20% space savings.
- Sharing copies use 8-bit SDR/sRGB. Existing outputs are not overwritten.
- No uploads, telemetry, screen monitoring, FFmpeg or Homebrew dependencies at runtime.
- German and English interface, with persistent language selection.
- Beta 3 reuses existing Desktop Folder Actions and preserves ClipShift.

## Install

1. Open the DMG and drag SnapShift into Applications.
2. Open the app and choose **Enable for Desktop** (or **Für Desktop aktivieren**).
3. Allow System Events automation and Desktop access if prompted.
4. Save a new HEIC/HEIF image directly on the Desktop.

Existing images are not processed in bulk. Full Disk Access and Screen Recording permission are not needed.

## Compatibility

macOS 14.0 or later, Apple silicon and Intel. Tested in use on Apple silicon with macOS 27.3; Intel and earlier supported versions have not yet been separately tested in use. Ad-hoc signed, not Developer ID signed or notarized. Format selection is a conservative heuristic.

## Build from source

On macOS with Xcode / Command Line Tools, run `./scripts/build.sh`. See [English documentation](README.en.md) for DMG packaging instructions.

## Deutsch

HDR behalten. Einfach teilen. SnapShift erstellt automatisch lokale PNG-/JPG-Teilen-Kopien neuer HEIC-/HEIF-Dateien auf dem Schreibtisch. Das HDR-Original bleibt erhalten. Kostenlos, ohne Cloud oder Telemetrie.

[Deutsche Anleitung](README.de.md) · [DMG herunterladen](https://github.com/PwnedG0blin/PwnedG0blin/releases/download/snapshift-v1.0.0-beta.3/SnapShift-1.0.0-beta.3-Mac.dmg)

## Support & license

[Report an issue](https://github.com/PwnedG0blin/SnapShift/issues) · [Contributing](CONTRIBUTING.md) · [MIT License](LICENSE)

Developed by [PwnedG0blin](https://github.com/PwnedG0blin)

Local · Free · No periodic polling

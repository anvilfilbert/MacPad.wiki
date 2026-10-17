# Download and Install

## Download

MacPad **1.4.0 (16)** is the current direct release:

- [MacPad-macOS-universal.dmg](https://github.com/anvilfilbert/MacPad/releases/download/v1.4.0/MacPad-macOS-universal.dmg)
- [MacPad-macOS-universal.dmg.sha256](https://github.com/anvilfilbert/MacPad/releases/download/v1.4.0/MacPad-macOS-universal.dmg.sha256)
- [Release notes and recorded SHA-256](https://github.com/anvilfilbert/MacPad/releases/tag/v1.4.0)

The same download is linked from [macpad.net](https://macpad.net/mac/).
GitHub Releases is the canonical download source; third-party mirrors may lag.
The app and DMG are Developer ID-signed, Apple notarization was accepted, and
the ticket is stapled to the DMG. Gatekeeper and downloaded installation/launch
checks passed. This is not a Mac App Store release.

## Verify the Download

From the folder containing both files:

```sh
shasum -a 256 -c MacPad-macOS-universal.dmg.sha256
```

Expected result:

```text
MacPad-macOS-universal.dmg: OK
```

## Install

1. Save your documents and quit any running copy of MacPad.
2. Open `MacPad-macOS-universal.dmg`.
3. Drag **MacPad** to **Applications**. Confirm replacement if updating.
4. Eject the disk image, then open MacPad from Applications.

If the checksum does not match, or macOS reports an unexpected damaged-app or
unidentified-developer warning, stop and use [Support](https://macpad.net/support/).
Do not disable Gatekeeper or remove quarantine to bypass the warning.

## Updating from Older Releases

Follow the same installation steps. Your saved text files remain at the locations
you chose. MacPad 1.4.0 starts with a new blank document rather than restoring
previous windows or tabs; use **File > Open Recent** to reopen saved work.

The old [1.3.1 ZIP](https://github.com/anvilfilbert/MacPad/releases/tag/v1.3.1)
is retained unchanged. It is ad-hoc-signed and not Apple-notarized; the new
release's signing status does not apply to that older artifact or local builds.

## Requirements

- macOS 14 or newer
- Apple Silicon or Intel Mac

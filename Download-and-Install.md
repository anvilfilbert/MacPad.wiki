# Download and Install

## Download

Get the latest release from:

[github.com/anvilfilbert/MacPad/releases/latest](https://github.com/anvilfilbert/MacPad/releases/latest)

Download:

- `MacPad-macOS-universal.zip`
- `MacPad-macOS-universal.zip.sha256`

## Verify the Download

From the folder containing both files:

```sh
shasum -a 256 -c MacPad-macOS-universal.zip.sha256
```

Expected result:

```text
MacPad-macOS-universal.zip: OK
```

## Install

1. Unzip `MacPad-macOS-universal.zip`.
2. Drag `MacPad.app` into Applications.
3. Open MacPad.

If macOS warns that the app is from an unidentified developer, right-click `MacPad.app`, choose **Open**, then confirm **Open**. MacPad is locally signed but not Apple-notarized.

## Requirements

- macOS 14 or newer
- Apple Silicon or Intel Mac

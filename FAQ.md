# FAQ

## Is MacPad a Notepad clone?

MacPad is modeled after Windows Notepad, but it is a native macOS app. The goal is familiar plain-text editing, not a full clone of every Windows implementation detail.

## Does MacPad store my unsaved text?

MacPad 1.4.0 does not persist unsaved text for recovery on relaunch. Save your
documents before quitting. Closing or quitting with unsaved changes prompts
you to decide what to keep.

## Will my windows and tabs reopen automatically?

No. Normal launch opens one new blank document. Reopen saved files through
**File > Open Recent**. Older session-restoration instructions and the former
Clear Session Data command do not describe 1.4.0.

## Does Open Recent store file contents?

No. Recent-file entries identify saved files; they are not copies of their
contents. Use **File > Open Recent > Clear Menu** to clear those entries without
deleting the files.

## Is MacPad signed and notarized?

Yes: the published 1.4.0 app and DMG are Developer ID-signed, Apple notarization
was accepted and the notarization ticket is stapled to the DMG. See
[Download and Install](Download-and-Install) for verification and setup.
Older 1.3.1 ZIPs and local development builds do not inherit this status.

## Is MacPad on the Mac App Store?

No. MacPad for Mac is distributed directly through GitHub Releases and
[macpad.net](https://macpad.net/mac/). MacPad Mobile is a separate app with its
own App Store listing. The Mac release does not change Mobile.

## Do MacPad and MacPad Mobile sync automatically?

No. They do not synchronize tabs, settings or recovery data. You can explicitly
open the same saved file from iCloud Drive or another location you control;
that file provider handles any synchronization.

## Are extensions or themes planned?

No. Extension, theme, language-aware, Markdown, and plugin-oriented features are outside MacPad's focused plain-text scope.

## Where should I report a security issue?

Do not open a public issue for security reports. Use [GitHub private vulnerability reporting](https://github.com/anvilfilbert/MacPad/security/advisories/new).

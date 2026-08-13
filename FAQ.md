# FAQ

## Is MacPad a Notepad clone?

MacPad is modeled after Windows Notepad, but it is a native macOS app. The goal is familiar plain-text editing, not a full clone of every Windows implementation detail.

## Does MacPad store my unsaved text?

No. Current MacPad session restore stores window/tab metadata and saved-file paths, but not document text.

## How do I clear session data?

Use **File > Clear Session Data**.

## Does Open Recent store file contents?

No. macOS stores only recent-file locations for the native **File > Open Recent** menu. Use **File > Open Recent > Clear Menu** to remove those entries.

## Why is MacPad not notarized?

MacPad is locally signed but not Apple-notarized. Releases include SHA-256 checksum files so downloads can be verified. Apple notarization may be added later if Developer ID signing becomes part of the release process.

## Are extensions or themes planned?

No. Extension, theme, language-aware, Markdown, and plugin-oriented features are outside MacPad's focused plain-text scope.

## Where should I report a security issue?

Do not open a public issue for security reports. Use [GitHub private vulnerability reporting](https://github.com/anvilfilbert/MacPad/security/advisories/new).

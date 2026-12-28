# cordova-plugin-file — path-containment hardening fork

Based on the unmodified npm release `cordova-plugin-file@6.0.2`. The plugin id and npm name are
unchanged. Pin this fork by full commit SHA, never by branch or tag:

    "cordova-plugin-file": "github:kobernyk-ttn/cordova-plugin-file#<COMMIT_SHA>"

Replace `<COMMIT_SHA>` with this fork's HEAD commit.

## Why

In 6.0.2 a relative path containing `..` can resolve outside the filesystem root the plugin was
asked to serve (CWE-22). This fork keeps resolved paths inside that root.

## What changed

Android (`src/android`)

- `Filesystem.normalizePath` collapses `.` and `..` completely; a `..` above the root is dropped, so
  `getFile` / `getDirectory` stay inside the root.
- `LocalFilesystem.resolveWithinRoot` compares canonical paths and is applied in both places where a
  `cdvfile:` URL becomes a file path: `filesystemPathForFullPath` (metadata, write, truncate, remove,
  list) and `toNativeUri` (read, copy and move). The second does not go through the first.
- `FileUtils.transferTo` converts a refusal the same way the other actions already do.

iOS (`src/ios/CDVLocalFilesystem.m`)

- `normalizePath:` has the same clamping.
- `filesystemPathForFullPath:` returns `nil` for a path that climbs above the root. The check is
  lexical and does not resolve symbolic links.
- The new name in copy / move is checked too; `setMetadata` and `removeRecursively` handle `nil`.

The `osx`, `windows` and `browser` sources are untouched.

## How a refusal looks

- Android: `IllegalArgumentException`, which `FileUtils` turns into `MalformedURLException`, reaching
  JavaScript as `ENCODING_ERR` (5). `remapUri` already catches it and returns `null`.
- iOS: `nil`, reported as `NOT_FOUND_ERR` (1) by most actions. `truncate` keeps upstream behaviour for
  a missing file: it changes nothing and reports 0.

## Limits

- Containment is only as narrow as the configured roots. On iOS the plugin registers `root` (`/`) and
  `library` by default unless the app sets `iosExtraFilesystems`.
- `testFileExists` / `testDirectoryExists` take raw paths and are unchanged; they only report existence.
- On Android, listing a directory that holds a symbolic link pointing outside the root fails with
  `ENCODING_ERR`.
- Not verified on a device on either platform.

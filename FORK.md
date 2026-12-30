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

Android, since `6.0.2+ttn.3`

- The `temporary` filesystem is rooted at `cache/cdvfile-temp`, not at the whole cache directory.
- The `files` filesystem and `cordova.file.dataDirectory` are `files/cdvfile-data`, not the whole
  `files` directory, where libraries keep their own state. Nothing is moved there from `files`
  (since `6.0.2+ttn.4`): values an earlier version stored directly in `files` are not readable.
- The `files-external` filesystem and `cordova.file.externalDataDirectory` are the app-private
  `files/cdvfile-documents`: nothing is written to shared storage. At start, files there older than
  24 hours are deleted. The old external files directory is left as it is (since `6.0.2+ttn.4`): the
  plugin neither reads nor clears it, so documents an earlier version saved there stay until the
  user or an uninstall removes them.
- The `content` filesystem is not registered: `content://…` and `cdvfile://localhost/content/…` do
  not resolve (`ENCODING_ERR`).
- `remapUri` builds the `file:` URI with `Uri.fromFile` from the already contained path.
- The rename shortcut in move is used only when the source is a local filesystem; any other source
  is copied and then removed.
- A write no longer sends `ACTION_MEDIA_SCANNER_SCAN_FILE`.
- `plugin.xml` no longer declares `WRITE_EXTERNAL_STORAGE`. The application directories need no
  permission; an app that registers a public external root has to declare it itself.

iOS (`src/ios/CDVLocalFilesystem.m`)

- `normalizePath:` has the same clamping.
- `filesystemPathForFullPath:` returns `nil` for a path that climbs above the root. The check is
  lexical and does not resolve symbolic links.
- The new name in copy / move is checked too; `setMetadata` and `removeRecursively` handle `nil`.

iOS, since `6.0.2+ttn.5` (`src/ios`)

- A path or a new name that contains a NUL character is refused before it is resolved.
- The `temporary` filesystem (the whole `tmp` directory) and the `assets-library` filesystem are not
  registered; the `assets-library` class and the AssetsLibrary framework are removed from the plugin. `requestFileSystem` finds the filesystem by name: `TEMPORARY` answers `NOT_FOUND_ERR`,
  `PERSISTENT` works as before, any other type answers `NOT_FOUND_ERR`.
- `getFile` ignores a `getDir` flag from the page. `getFile` and `getDirectory` answer
  `TYPE_MISMATCH_ERR` when the entry exists with the other type, also with `create: true`.
- `remove`, `removeRecursively` and `moveTo` compare the normalized path with the filesystem root and
  answer `NO_MODIFICATION_ALLOWED_ERR` for the root itself, however it is written.
- The `testFileExists` and `testDirectoryExists` actions are removed.
- Since `6.0.2+ttn.6`: `requestAllPaths` reports only `dataDirectory` and `documentsDirectory`.
  `cordova.file.tempDirectory`, `cacheDirectory`, `applicationDirectory`,
  `applicationStorageDirectory` and `syncedDataDirectory` stay `null`, and `Library/Cloud` is no
  longer created.
- Since `6.0.2+ttn.7`: the path check splits on every `/`, also one followed by a combining character.

The `osx`, `windows` and `browser` sources are untouched.

## How a refusal looks

- Android: `IllegalArgumentException`, which `FileUtils` turns into `MalformedURLException`, reaching
  JavaScript as `ENCODING_ERR` (5). `remapUri` already catches it and returns `null`.
- iOS: `nil`, reported as `NOT_FOUND_ERR` (1) by most actions; `getFile`, `getDirectory`, `copyTo` and
  `moveTo` report a NUL as `ENCODING_ERR` (5). `truncate` keeps upstream behaviour for
  a missing file: it changes nothing and reports 0.

## Limits

- Containment is only as narrow as the configured roots. On iOS the plugin registers `root` (`/`) and
  `library` by default unless the app sets `iosExtraFilesystems`.
- On Android `testFileExists` / `testDirectoryExists` take raw paths and are unchanged; they only report
  existence.
- On Android, listing a directory that holds a symbolic link pointing outside the root fails with
  `ENCODING_ERR`.
- Android: write, read, resolve and opening a written file were checked on an emulator (API 37) in a
  debug build. iOS is not verified on a device.

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.10] - 2026-12-31

### Changed

- The toolbar Refresh button now reconnects to the last successful SSH/SFTP target and reloads the remote file tree. Refresh ends any in-progress transfer and clears the queue so you can preview again.

### Fixed

- Closed SSH or SFTP sessions now clear the plugin's connection state even when a separate SSH process is still running.
- SSH keepalives detect unresponsive connections, and opening a new SSH/SFTP session has a timeout.
- Late results from interrupted previews and uploads are discarded after Refresh.

## [0.0.9] - 2026-12-25

### Fixed

- Limit the connection target selector width and truncate long connection names so they do not disrupt the toolbar layout.
- Box selection in an expanded local folder now uses each entry's own row, so dragging over child files no longer selects the parent folder outside the drag range.

## [0.0.8] - 2026-10-19

### Added

- Resize the Local, Remote, Queue, and Log panels by dragging their dividers; panel widths are saved across sessions.
- Retry failed files after a transfer completes. Successful retries clear their previous error state.

### Fixed

- Prevent stale asynchronous folder scans from re-adding files after their selection has been cleared or changed.
- Disable Preview while folder selection scans are still pending.

## [0.0.7] - 2026-09-19

### Changed

- Speed up large source-tree previews with up to 16 concurrent, bounded SFTP `stat` requests instead of serial metadata checks.
- Upload files up to 4 MiB with a bounded pool of up to 8 concurrent files, each using a shallow 4-request SFTP write pipeline.
- Keep files larger than 4 MiB exclusive and preserve the configured high-depth SFTP pipeline for maximum large-file throughput.
- Treat skipped files as non-blocking within small-file batches, so later uploads continue to use file-level concurrency when unchanged files appear in the queue.
- Safely handle concurrent creation of the same remote parent directory during parallel small-file uploads.

## [0.0.6] - 2026-08-11

### Fixed

- Unchecking a folder now actually drops its files from the upload. Previously an unrelated checkbox change could re-derive the folder as checked while its contents were still being collected, so the late response silently re-added the whole subtree to the selection — Preview uploaded files the user had just unselected

### Added

- Per-file transfer progress: while a file uploads, its queue row now shows a live progress bar (bytes done vs. total size) and the transfer speed (e.g. `2.5 MB/s`), in addition to the overall file-count progress bar

### Changed

- Large-file uploads are up to ~3x faster on high-latency links: the SFTP write pipeline is now 128KB × 128 (16MB in flight) instead of ssh2's default 32KB × 64 (2MB), which was the bandwidth-delay-product ceiling on WAN connections (measured ~8 MB/s at 200ms RTT → ~28 MB/s). Tune via `syncAnchor.transferChunkSizeKB` and `syncAnchor.transferConcurrency` (e.g. 256 concurrency for 200ms+ RTT links)

## [0.0.4] - 2026-08-09

### Fixed

- Box-select in the local tree no longer gets stuck when the drag is released past the bottom edge of the panel: the release happened outside the webview, so the old `mouseup` never fired and the selection rectangle stayed on screen without selecting anything. Drags now use pointer capture — a release anywhere still toggles the boxed rows and the rectangle always disappears

## [0.0.3] - 2026-08-09

### Fixed

- Live connection scanning on Windows now forces PowerShell to emit UTF-8, so non-ASCII SSH config aliases (e.g. `Host 算力自由T4`) are decoded correctly instead of surfacing as mojibake (`��������T4`) that never matches the config entry and fails to connect with `getaddrinfo EINVAL`
- Checking a folder now selects the subfolders inside it as well as the files: previously only the files were tracked, so a folder checked while still collapsed came back with its subfolders unchecked — and the parent showing a half-check — the moment it was expanded

## [0.0.2] - 2026-08-08

### Changed

- New extension icon

## [0.0.1] - 2026-08-08

### Added

- Full-screen webview panel with four columns: local file tree, remote reference tree, transfer queue, and log
- Activity Bar entry: click the icon → panel opens full-screen, sidebar auto-closes
- **Live connection detection**: the dropdown lists only SSH sessions that are open *right now*, found by scanning `ssh`/`ssh.exe` processes at the OS level (Windows: PowerShell `Get-CimInstance`; POSIX: `ps`), auto-refreshing every 5 seconds. The current connection is marked and pre-selected.
- Connection parameters (port, user, identity file) auto-resolved from `~/.ssh/config` when the target host has an entry; command-line `-p` / `-l` / `user@host` also parsed
- Remote base picker: breadcrumb + directory list + "Select this dir"
- Local base, remote base, and last-used connection remembered across sessions
- Relative-path upload with overwrite-only semantics: **never deletes remote files**
- Incremental skip for files identical on both sides (size + mtime)
- Path-traversal guard: relative paths escaping the remote base are rejected
- `.gitignore`-aware excludes: entries matching `syncAnchor.excludes` **or** the local base's `.gitignore` are greyed out with an `excluded` badge and a disabled checkbox
- Configurable exclude patterns (`syncAnchor.excludes`, default `.git`)
- Optional backup of overwritten remote files to `~/.sync-anchor-backup/<timestamp>/`
- Folder tri-state selection: checking a folder recursively checks its contents, partial selection shows an indeterminate half-check, unchecking propagates to children; queue deduplicated by relative path
- Drag-to-box-select in the local tree (desktop-style selection rectangle, toggle semantics, clamps to viewport, starts even in the gutter left of the tree)
- Streaming preview: files appear in the transfer queue one by one as they are compared with the remote, each marked `new` / `overwrite` / `skip`, with auto-scroll
- Selection auto-clears after a successful upload; Refresh clears the queue and cancels an in-progress preview (stale diff results are discarded)
- Disconnect detection: closing the SSH session greys the connection indicator, clears the remote tree, and disables Preview/Upload
- Log capped at 2000 lines with a Clear button; mirrored to the "SyncAnchor" Output channel
- Live diff error classification: `ENOENT` means *new file*, other stat failures (e.g. dropped connection) are surfaced as `error` instead of being mislabelled

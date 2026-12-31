# roar — Outstanding Work

Tracked findings from a code/security/feature review (2026-12). Each item
notes where it lives, how it was verified, and what "done" looks like.

## P0 — Correctness bugs (verified against a live FUSE mount)

### 1. Split-RAR continuation volumes misdetected as independent archives
- **Where:** `internal/roar/archive.go`, `isFirstRarPart()`
- **Bug:** matches any name ending in `.rar`, not just `.part1.rar` / plain
  `.rar`. `split.part2.rar`, `split.part3.rar`, etc. are each treated as
  their own "first part" archive.
- **Effect:** bogus, empty virtual directories appear in the mount for
  every continuation volume beyond part 1 (confirmed live: `split.part2`,
  `split.part3` show up as empty dirs next to the real `split` dir).
  Directly undermines split-RAR support — the project's primary goal.
- **Why CI misses it:** the bogus entries are baked into the golden fixture
  `tests/data/functional-tests/results/part1-split.txt`, so the diff passes.
- **Fix:** only recognize `.part1.rar` or bare `.rar` (no `.partN.` prefix)
  as a first part. Exclude `.part2.rar`+ from directory-entry generation,
  the same way `.r00`/`.r01` already are correctly excluded.
- **Also update:** `tests/data/functional-tests/results/part1-split.txt`
  (remove the bogus entries from the golden output) and add a unit test
  case to `TestIsFirstRarPart` for `archive.part2.rar` / `archive.part3.rar`
  expecting `false`.

### 2. Archive silently shadows a same-named real file/directory
- **Where:** `internal/roar/directory.go`,
  `addActualSourceDirectoryEntries` / `addArchiveVirtualDirectories`
- **Bug:** both functions write into the same `entries` map keyed by plain
  filename with no collision check; whichever runs second wins.
- **Effect:** a real pass-through file `archive` next to `archive.rar`
  becomes completely inaccessible (`cat` reports "Is a directory"), with no
  log, warning, or error. Confirmed live.
- **Risk:** archives are often untrusted/downloaded content — a
  maliciously named archive can hide pre-existing data with no trace.
- **Fix:** detect the collision explicitly in `listDirectoryEntries`,
  log a warning naming both paths, and pick a documented precedence
  (real file/dir should probably win over the archive-derived virtual
  entry; or expose both under distinct, non-colliding names).
- **Also add:** a test covering a real file and an archive sharing a base
  name in the same directory.

### 3. Archive scan failures present as a silently-empty directory
- **Where:** `internal/roar/directory.go`, `addArchiveDirectoryEntries`
  returning through `listDirectoryEntries` to `fuse.go`'s `Readdir`
- **Bug:** a scan failure (corrupt archive, missing split volume, archive
  mid-copy) correctly becomes `ENOENT`, but `getdents64`/`ls` treat
  `ENOENT` from an already-opened directory handle as "end of listing"
  rather than an error.
- **Effect:** a broken/incomplete archive looks exactly like a
  legitimately empty folder — no visible error to anyone browsing the
  mount, only in roar's own logs.
- **Fix:** investigate returning a different errno (e.g. `EIO`) on scan
  failure vs. genuine absence; confirm which errno actually surfaces
  visibly in common tools before picking one. At minimum, log the failure
  at a level operators will notice.

## P1 — Performance (real, but narrower blast radius)

### 4. No caching at the extraction layer
- **Where:** `internal/roar/read.go`, `extractFileRange` /
  `extractZipFileRange`
- **Bug:** every FUSE `Read()` call (~128KB) re-opens the archive and
  linearly discards from byte 0 up to the requested offset.
- **Effect:** sequential reads of a large file re-decompress from the
  start on every page fault — effectively O(n²). Worst for RAR5/solid
  archives and split RARs (re-walks volumes every call too).
- **Fix:** cache a decompression cursor/reader per open file handle for
  sequential access; reuse the stream instead of restarting it.

### 5. No caching of archive metadata
- **Where:** `internal/roar/directory.go`, `addArchiveDirectoryEntries`
- **Bug:** `scanArchive`/`scanZipArchive` (a full listing) runs on every
  single `Readdir`/`Lookup` into an archive directory.
- **Fix:** cache per-archive-path listings, invalidated by the archive
  file's own mtime/size — no watcher needed, consistent with the existing
  "always re-derive but cheaply" design.

### 6. `Getattr` never reports real mtime → stale cached reads
- **Where:** `internal/roar/fuse.go`, `RarFSFile.Getattr`
- **Bug:** `out.SetTimes(nil, nil, nil)` discards `FileEntry.ModTime`,
  which the struct already tracks. Combined with `FOPEN_KEEP_CACHE` in
  `Open()`, content changes to an already-opened pass-through file never
  get picked up (confirmed live: edited file content wasn't re-read).
- **Fix:** report real mtime/size in `Getattr`. Reconsider whether
  `FOPEN_KEEP_CACHE` should apply to pass-through entries at all, since
  their underlying file can change independently of roar.

## P2 — Documentation accuracy (cheap, do alongside anything above)

### 7. README claims an inotify-based "automatic change detection" feature
- Never implemented anywhere in the project's git history. Replace with
  an accurate description: roar re-derives directory/archive state fresh
  from disk on every access, so additions/removals/renames are reflected
  immediately without a watcher (verified live) — but note the stale-read
  caveat from item 6 until it's fixed.

### 8. README documents a `--archive-layout inline|pseudo-dir` flag
- `cmd/roar/main.go` only defines `-v`/`--version` and `--allow-other`.
  Either remove the flag from the docs or implement it if the alternate
  layout is actually wanted.

### 9. Vestigial watcher references in `cmd/roar/main.go`
- The "Clean up the watcher" comment and the no-op `rfs.Close()` in
  `internal/roar/mount.go` are leftovers from the removed inotify code.
  Clean up the comment so it doesn't mislead readers; `Close()` can stay
  a no-op unless item 4/5's caching needs cleanup on unmount.

### 10. Docker run instructions incomplete
- README's Docker section only documents `docker pull`, not the
  `--device /dev/fuse` / capability flags actually needed to run the
  image. Add a working `docker run` example.

## P3 — Nits (bundle with nearby work, don't do standalone)

- `addArchiveVirtualDirectories` redundantly re-`os.ReadDir`s the same
  directory `addActualSourceDirectoryEntries` already walked.
- `isRarFile` recompiles its regex on every call
  (`regexp.MatchString`) instead of a package-level `regexp.MustCompile`.
- `addArchiveDirectoryEntries`'s merge branch (around line 158) can leave
  a stale `file` pointer on an entry later flagged as a directory, for a
  malformed archive with both a file `foo` and a nested `foo/bar.txt`.
  Harmless today (callers check `isDir` first) but fragile.
- `RarFSFile.Open` doesn't inspect open `flags` to explicitly reject
  write access — works today only because no `Writer`-type interface
  exists (falls back to `ENOSYS`).

---

**Suggested order:** 1 → 2 → 3 → 7/8/9/10 (cheap, bundle in) → 6 → 4/5 → P3.

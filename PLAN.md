# roar — Project Plan

## Purpose

roar looks for compressed archives (RAR and ZIP) in a directory on a POSIX machine and presents their contents through a read-only FUSE mount as if the archives didn't exist — files inside an archive appear as ordinary files and directories, alongside any non-archive files that are passed through unchanged. Its primary goal is robust support for split RAR archives, in both the old (`.rar`/`.r00`/`.r01`) and new (`.partN.rar`) naming schemes.

## Goals and current status

Status key: ✅ met · ⚠️ partially met · ❌ not met.

1. **⚠️ Split-RAR support (primary goal).** Old-style `.r00`/`.r01` continuation volumes work correctly. New-style `.part2.rar`+ continuation volumes are misdetected as independent archives, producing bogus empty directories in the mount — see Issue 1.
2. **⚠️ Transparent presentation of RAR/ZIP contents as regular files.** Works for the common case, verified live against the real functional-test fixtures. Breaks when a real file/directory shares a name with an archive's base name — see Issue 2.
3. **✅ Correct handling of sub-directories nested inside an archive.** Verified live: nested archive directories show up and are navigable, including multiple levels deep.
4. **❌ Sane behavior when a file already exists in the directory.** Currently the archive-derived entry silently wins with no warning, hiding the real file entirely — see Issue 2.
5. **⚠️ Pass-through of non-archive files, unchanged.** Works in the base case, but is not protected from the same silent-collision failure as Issue 2.
6. **✅ Read-only safety.** No write-capable FUSE node interfaces are implemented, so the mount is read-only by construction.
7. **❌ Acceptable performance on real-world archive sizes.** No caching exists at the extraction layer or the metadata layer; every read and every directory listing re-does full archive I/O from scratch — see Issues 4 and 5. Fine for the small test fixtures in this repo, not fine for real media files.
8. **✅ Reflects changes to the source directory without a restart.** Verified live: adding/removing archives and plain files in the source directory shows up on the next access, with no watcher needed, because nothing is cached at the directory-listing layer.
9. **❌ Accurate documentation of what's implemented.** The README currently describes an inotify-based change-detection feature and an `--archive-layout` flag, neither of which exists in the code — see Issues 7 and 8.

## Known issues blocking full completion

Each issue below is evidence for the gaps above; numbers match the review that produced them.

### Issue 1 — Split-RAR continuation volumes misdetected as independent archives (blocks Goal 1)
`isFirstRarPart()` in `internal/roar/archive.go` matches any name ending in `.rar`, not just `.part1.rar` / plain `.rar`, so `split.part2.rar`, `split.part3.rar`, etc. are each treated as their own "first part" archive. Confirmed live: `split.part2` and `split.part3` show up as empty, bogus directories next to the real `split` directory. The bogus entries are even baked into the golden fixture `tests/data/functional-tests/results/part1-split.txt`, so CI doesn't catch it. Fix: only recognize `.part1.rar` or bare `.rar` (no `.partN.` prefix) as a first part, and update the fixture plus `TestIsFirstRarPart` accordingly.

### Issue 2 — Archive silently shadows a same-named real file/directory (blocks Goals 2, 4, 5)
`addActualSourceDirectoryEntries` and `addArchiveVirtualDirectories` in `internal/roar/directory.go` both write into the same `entries` map keyed by plain filename, with no collision check; whichever runs second wins. Confirmed live: a real pass-through file `archive` next to `archive.rar` becomes completely inaccessible (`cat` reports "Is a directory"), with no log, warning, or error. Since archives are often untrusted/downloaded content, this also means a maliciously named archive can hide pre-existing data with no trace. Fix: detect the collision explicitly, log a warning naming both paths, and pick a documented precedence.

### Issue 3 — Archive scan failures present as a silently-empty directory
A scan failure (corrupt archive, missing split volume, archive mid-copy) in `addArchiveDirectoryEntries` correctly becomes `ENOENT` from `Readdir`, but `getdents64`/`ls` treat `ENOENT` from an already-opened directory handle as "end of listing" rather than an error. A broken/incomplete archive therefore looks exactly like a legitimately empty folder, with no visible error to anyone browsing the mount. Fix: investigate a different errno (e.g. `EIO`) and/or louder logging.

### Issue 4 — No caching at the extraction layer (blocks Goal 7)
`extractFileRange`/`extractZipFileRange` in `internal/roar/read.go` re-open the archive and linearly discard from byte 0 up to the requested offset on every single FUSE `Read()` call. Sequential reads of a large file re-decompress from the start on every ~128KB page fault — effectively O(n²), worst for RAR5/solid archives and split RARs. Fix: cache a decompression cursor/reader per open file handle for sequential access.

### Issue 5 — No caching of archive metadata (blocks Goal 7)
`scanArchive`/`scanZipArchive` in `internal/roar/directory.go` run a full archive listing on every single `Readdir`/`Lookup` into an archive directory. Fix: cache per-archive-path listings, invalidated by the archive file's own mtime/size.

### Issue 6 — `Getattr` never reports real mtime, causing stale cached reads
`RarFSFile.Getattr` in `internal/roar/fuse.go` calls `out.SetTimes(nil, nil, nil)`, discarding `FileEntry.ModTime` even though the struct already tracks it. Combined with `FOPEN_KEEP_CACHE` in `Open()`, content changes to an already-opened pass-through file never get picked up — confirmed live. Fix: report real mtime/size in `Getattr` and reconsider `FOPEN_KEEP_CACHE` for pass-through entries.

### Issue 7 — README claims a nonexistent inotify-based change-detection feature (blocks Goal 9)
Never implemented anywhere in the project's git history. Goal 8 is actually met today, just not by a watcher — replace the README claim with an accurate description of the real "always re-derive from disk" design, noting the Issue 6 staleness caveat.

### Issue 8 — README documents a nonexistent `--archive-layout` flag (blocks Goal 9)
`cmd/roar/main.go` only defines `-v`/`--version` and `--allow-other`. Either remove the flag from the docs or implement it.

### Issue 9 — Vestigial watcher references in `cmd/roar/main.go`
The "Clean up the watcher" comment and the no-op `rfs.Close()` in `internal/roar/mount.go` are leftovers from the removed inotify code; harmless but misleading to a reader.

### Issue 10 — Docker run instructions incomplete
README's Docker section only documents `docker pull`, not the `--device /dev/fuse` / capability flags actually needed to run the image.

### Nits (bundle with nearby work, don't do standalone)
`addArchiveVirtualDirectories` redundantly re-reads a directory `addActualSourceDirectoryEntries` already walked; `isRarFile` recompiles its regex on every call instead of using a package-level `regexp.MustCompile`; `addArchiveDirectoryEntries`'s merge branch can leave a stale `file` pointer on an entry later flagged as a directory, for a malformed archive with colliding file/directory names; `RarFSFile.Open` doesn't inspect open flags to explicitly reject write access (works today only because no `Writer`-type interface exists).

---

**Suggested order:** Issue 1 → Issue 2 → Issue 3 → Issues 7/8/9/10 (cheap, bundle in) → Issue 6 → Issues 4/5 → Nits.

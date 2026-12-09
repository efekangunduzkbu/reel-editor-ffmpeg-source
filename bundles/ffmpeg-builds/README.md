# Corresponding source: FFmpeg-Builds n9.1-15-gf808c539ae (Linux x86-64, Windows x86-64)

## Status

Complete: every component the binaries are built from is included.

Reel Editor ships `ffmpeg` and `ffprobe` from FFmpeg-Builds (https://github.com/BtbN/FFmpeg-Builds), autobuild
`autobuild-2026-12-08-12-40`, `ffmpeg-n9.1-15-gf808c539ae-linux64-gpl-9.1.tar.xz` and
`ffmpeg-n9.1-15-gf808c539ae-win64-gpl-9.1.zip`. They are licensed GPL-3.0-or-later (`--enable-gpl
--enable-version3`).

This bundle holds the corresponding source (see "Status" above for whether it is complete):
- `ffmpeg-*.tar.xz`: FFmpeg at commit f808c539ae0d367d5f5a484d06741108ae4ab51f;
- `recipe-*.tar.xz`: the build recipe at commit 451e14d68f79cb7aa7916ff7f50961fc306ffb1f (build scripts, patches, toolchain Dockerfiles);
- `stage-*.tar.xz`: every library the recipe builds into those binaries, produced by the recipe's own download step
  at that commit, run in the recipe's own base image (digest in `manifest.json`). `manifest.json` gives each one's
  repository, revision, the exact download step and which binaries use it. Generated files that the download
  step itself creates (for example `autoreconf` output, vendored Rust crates) are included as produced.

Components the download step could not fetch on a CI runner were obtained separately and verified; their manifest
entry has a `prefetched` field with the origin and the verification.

To rebuild (we have not test-built from this bundle; the steps follow the recipe's own scripts):
1. Verify the files: `sha256sum -c SHA256SUMS`. Unpack the recipe.
2. Copy each `stage-*` archive into the recipe's `.cache/downloads/` under its `cache_name` from `manifest.json`
   (`<stage>_<sha256 of the download step>.tar.xz`, the name `download.sh` and `generate.sh` use). `download.sh`
   then skips those downloads.
3. Run `./makeimage.sh linux64 gpl 9.1` (or `win64`). It builds the stage images from those archives; the toolchain
   base images come from the recipe's `images/` Dockerfiles or ghcr.io/btbn/ffmpeg-builds.
4. Unpack the FFmpeg archive and make it a git repository (`git init -b src && git add -A && git commit -m src`).
   `build.sh` clones FFmpeg inside its build container (only `ffbuild/` is mounted, and emptied first), so serve the
   repository at a URL the container can reach (for example `git daemon --export-all --base-path=<parent dir>`),
   then run `FFMPEG_REPO_OVERRIDE=<that URL> GIT_BRANCH_OVERRIDE=src ./build.sh linux64 gpl 9.1` (or `win64`).
   Without the override `build.sh` clones FFmpeg from GitHub.

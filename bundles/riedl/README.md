# Corresponding source: Martin Riedl FFmpeg 9.1 release build 1795207104 (macOS arm64)

## Status

Complete: every component the binaries are built from is included.

Reel Editor ships `ffmpeg` and `ffprobe` from Martin Riedl's FFmpeg Build Server
(https://ffmpeg.martin-riedl.de), release `1795207104_9.1` for macOS arm64. They are licensed GPL-3.0-or-later
(`--enable-gpl --enable-version3`).

This bundle holds the corresponding source (see "Status" above for whether it is complete):
- `recipe-*.tar.xz`: the build script (Apache-2.0) at commit 78d7b7d9ff77fe8442c727636c0386a8a23b6adf, the `main` commit that set FFmpeg 9.1
  (2026-11-20 18:15 UTC, two hours before the build). Its `version/` files equal the build's published
  `versions.txt`.
- One original release archive per component, from the URL in the build script with the version from `version/`.
  `manifest.json` lists URL, version, SHA-256 and whether the component is linked into the binaries or is a
  build tool (nasm, ninja, pkg-config; the build host's cmake is not included).
- `x264-0480cb05fa18.tar.gz`: the script downloads x264 `master` without a commit. master has been
  0480cb05fa188d37ae87e8f4fd8f1aea3711f7ee since 2025-09-10, before and after the build, so that is the source used. The binary reports
  `0.165.x`, which is what x264 prints when built from an archive without git history.
- `rav1e-*-vendored-crates.tar.xz`: the Rust crates linked into librav1e, vendored from the tag's Cargo.lock.

To rebuild on an Apple Silicon Mac: unpack the recipe and run `./build.sh` (see its README); point its downloads at
these archives to build offline. Verify the files first: `sha256sum -c SHA256SUMS`.

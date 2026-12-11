# Reel Editor: FFmpeg corresponding source

Reel Editor installs prebuilt `ffmpeg` and `ffprobe` executables (FFmpeg 9.1). They are licensed
**GPL-3.0-or-later**. This repository is where the **complete corresponding source** for exactly those binaries is
offered, as GPL-3.0 §6 requires. It covers FFmpeg, every library built into the executables, and the scripts used to
build them.

The source archives are large, so they are **assets of this repository's GitHub Releases**, not files in Git. The
repository itself holds the manifests, checksums, licence texts and this documentation.

## Status

Both bundles are complete. See [`STATUS.md`](STATUS.md) for what was verified, the Xvid provenance record, and
what was **not** tested: the binaries have not been rebuilt from these bundles. A release is marked complete
only when every component of every bundle is included.

## Which binaries each bundle covers

| Platform | Binary build (as pinned by Reel Editor) | Binary archive SHA-256 | Source bundle |
|---|---|---|---|
| Linux x86-64 | FFmpeg-Builds autobuild `autobuild-2026-12-08-12-40`, `ffmpeg-n9.1-15-gf808c539ae-linux64-gpl-9.1.tar.xz` (`ffmpeg -version`: `n9.1-15-gf808c539ae-20261208`) | `292bfbbe3647d890b66d422167857c7e1edb10bb992a65f63340f1b20e885192` | `ffmpeg-builds` |
| Windows x86-64 | same autobuild, `ffmpeg-n9.1-15-gf808c539ae-win64-gpl-9.1.zip` | `ed522ab6f0c519e4f73c85de56ad19443cf8d569186e487b3094698ad2cfa604` | `ffmpeg-builds` |
| macOS arm64 | Martin Riedl build `1795207104_9.1` (`ffmpeg.zip`, `ffprobe.zip`; signed, Developer ID team `KU3N25YGLU`) | `ffmpeg.zip` `1f66e9a690a7f1c9e60b012379f8869c11818d1797f45b21dbb2f2564ba61ae1`, `ffprobe.zip` `6ef2df5f575042923a28537ab37adf936f28bf3e7b85de23a1447ed447ec1dbd` | `riedl` |

The extracted executables Reel Editor accepts:

| Platform | `ffmpeg` SHA-256 | `ffprobe` SHA-256 |
|---|---|---|
| Linux x86-64 | `473050a01163d457475dbac8272ffdd3512e875ec66889c0e7433f7287cb2ea6` | `410fece65f0d0438a056119c12fc046d0d60c0e812d5aafc8dcac51443980c10` |
| Windows x86-64 | `d609283525ac79547a24c528b01a3aaed04d3c9cd4b6928f944940335ce99423` | `d594c56c9fe3d1063269d7aec719f161542f5b467a483be8df2a9dffcc5ccfa9` |
| macOS arm64 | `bc18dd239c4e699e080f0d92d3707004a160da54e12f8d4946e4145080143d40` | `9f0f5582b5d59c26279309b71fa8d7e2cec23910a2dfb0212e6724f2e18a521d` |

Each installed copy has a `SOURCE.txt` next to the executables that names its bundle and this location.

## What a bundle contains

`bundles/<bundle>/` holds:
- `manifest.json`: every component, with its repository and revision (or URL and version), which binaries use it,
  how it was obtained, and the SHA-256 and size of its archive;
- `SHA256SUMS`: checksums of every archive, for `sha256sum -c`;
- `README.md`: what the bundle covers and how to rebuild the binaries from it.

- **`ffmpeg-builds`** (Linux, Windows): FFmpeg at commit `f808c539ae0d367d5f5a484d06741108ae4ab51f`; the
  [FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) recipe at commit
  `451e14d68f79cb7aa7916ff7f50961fc306ffb1f` (build scripts, patches, toolchain Dockerfiles); and one archive per
  recipe stage enabled for `linux64`/`win64` `gpl` `9.1`, produced by the recipe's own download step in the
  recipe's own base image (digest recorded).
- **`riedl`** (macOS arm64): Martin Riedl's [build script](https://git.martin-riedl.de/ffmpeg/build-script) at
  commit `78d7b7d9ff77fe8442c727636c0386a8a23b6adf`; the release archive of every component from the URL in the
  script; x264 at commit `0480cb05fa188d37ae87e8f4fd8f1aea3711f7ee`; rav1e's Rust crates vendored from its
  `Cargo.lock`.

Where a recipe builds something the shipped executables don't use (for example SDL, used only by `ffplay`), the
bundle is a superset. Build tools the recipes download are included; compilers and general-purpose system tools are
not.

Components that a recipe's download step could not fetch automatically were obtained separately and verified; their
`manifest.json` entry has a `prefetched` field recording the origin and the verification.

## Download and verify

Each bundle is one GitHub Release of this repository, with the archives under their original names:

| Bundle | Release tag |
|---|---|
| `ffmpeg-builds` | `ffmpeg-builds-n9.1-15-gf808c539ae-gpl-2026-12-08` |
| `riedl` | `riedl-9.1-arm64-1795207104` |

With the GitHub CLI (`gh`) and `sha256sum`:

```sh
git clone https://github.com/efekangunduzkbu/reel-editor-ffmpeg-source
cd reel-editor-ffmpeg-source
B=riedl; TAG=riedl-9.1-arm64-1795207104      # or: B=ffmpeg-builds; TAG=ffmpeg-builds-n9.1-15-gf808c539ae-gpl-2026-12-08
gh release download "$TAG" -D "dl/$B"
cp "bundles/$B/SHA256SUMS" "dl/$B/SHA256SUMS.repo"
cd "dl/$B"
cmp SHA256SUMS SHA256SUMS.repo                # the release's checksums equal the ones committed here
sha256sum -c SHA256SUMS                       # every line must print OK
```

Without `gh`, download every asset of the release from the Releases page into one directory and run the same
`sha256sum -c`. Then follow the bundle's `README.md` to rebuild.

## Licences

The executables are GPL-3.0-or-later as a whole (`--enable-gpl --enable-version3`); the GPL-3.0 text is in
[`LICENSES/GPL-3.0.txt`](LICENSES/GPL-3.0.txt). Each component keeps its own licence. The licence and notice files
found at the top of each component's archive are copied, unchanged, into `LICENSES/<bundle>/<component>/`; the
archives themselves are authoritative. Where a component has no separate licence file (libglvnd,
nv-codec-headers), a `WHERE.txt` in its folder says where its licence text is.

## Contact

Open an issue in this repository if any part of the source is missing, unreadable or does not match a checksum.

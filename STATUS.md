# Status

Last updated 2026-12-10.

| Bundle | Covers | Components | Content | Release |
|---|---|---|---|---|
| `ffmpeg-builds` | Linux x86-64, Windows x86-64 | 126 | complete (see the Xvid note) | `ffmpeg-builds-n9.1-15-gf808c539ae-gpl-2026-12-08` |
| `riedl` | macOS arm64 | 39 | complete | `riedl-9.1-arm64-1795207104` |

Both releases are **complete**: every component of every bundle is included. The project owner reviewed this
publication, including the Xvid note below, and approved it on 2026-12-10. Until then both were published as
pre-releases with the same files; no file changed when that flag was removed.

## What has and has not been verified

- Verified: every archive's SHA-256 matches `SHA256SUMS` after download from these releases; building the bundles
  twice produced byte-identical archives and manifests; each component's revision comes from the recipe at the
  pinned commit (see each bundle's `README.md`).
- **Not verified:** the binaries have **not** been rebuilt from these bundles, so we make no claim that a rebuild
  reproduces them, bit for bit or otherwise. The bundles are the complete corresponding source; they are not
  an independently verified reproducible build. The rebuild steps in each bundle's `README.md` follow the
  recipes' own scripts but have not been test-run.

## Xvid (`ffmpeg-builds`, stage `50-xvid.sh`)

The recipe checks out `https://svn.xvid.org/trunk/xvidcore@2204`. svn.xvid.org refuses automated checkouts, so this
component was obtained separately, from the [Software Heritage](https://www.softwareheritage.org/) archive of that
repository:

- origin `http://svn.xvid.org`, snapshot `swh:1:snp:fee9a0da753125bec1e9f2dfcf07bdc05e78f55f` (visit 2026-12-08);
- revision `swh:1:rev:fbfcdf3aa5bf2c8ec4bee759a946125746dae5f7`, recorded by Software Heritage as SVN revision
  `2204` of repository `060a26f8-e6a2-0410-8959-474133d486e0` (svn.xvid.org);
- directory `trunk/xvidcore` = `swh:1:dir:9e76e1ee5373afb756a57c6380f252eeefc96336`.

How it was verified (2026-12-09):
- The archive's file tree hashes to exactly that directory identifier (a git tree hash, computed locally).
- 148 of its 234 files had been checked out directly from svn.xvid.org at r2204 before the server stopped
  answering. All 148 match byte for byte, as checked against the SHA-1 checksums the server sent.

One known difference from an `svn checkout`: SVN keywords such as `$Id$` and `$Date$` are not expanded. They occur only
in comments and plain-text documents, so the compiled library is the same. The archive is packed as `./xvid/`, the
same layout as the recipe's checkout. Its manifest entry (`prefetched`) records all of this. The project owner
accepted this copy as Xvid's corresponding source on 2026-12-10.

# SwiftRip-libdvdcss — Repository Instructions

Read the shared `AGENTS.md` first. The GitHub repository is
`fahlman/SwiftRip-libdvdcss` (public, GPL-2.0, see `COPYING`).

## Purpose

This repository holds SwiftRip's pinned copies of VideoLAN's libdvdcss source,
taken from `https://code.videolan.org/videolan/libdvdcss.git`.

- `swiftrip-libdvdcss-<version>` tags point at the unchanged VideoLAN commit for
  that release. They are the pinned source.
- `master` is the default branch, not a release. Its `meson.build` says 1.6.0,
  but its VideoLAN source stops at `2682a4a` (January 17, 2026), 27 commits
  before the 1.6.0 tag. For a release's source, use its tag.
- `swiftrip-1.5.0` is the branch for the 1.5.0 pin.
- The library source, `README.md`, `INSTALL`, `NEWS`, and `.gitlab-ci.yml` are
  VideoLAN's. `AGENTS.md`, `CLAUDE.md`, `SECURITY.md`, and this file are
  SwiftRip's, and are only on `master`.

## Toolchain

- Language: C (`c_std=c17`), built with Meson 0.60.0 or newer, as `meson.build`
  declares. Swift language mode: not applicable.
- Compiler, SDK, and minimum macOS are not set here. SwiftRip-Tools' current
  arm64 build sets an explicit minimum macOS (`SWIFTRIP_TOOLS_MIN_MACOS` in its
  `Scripts/lib/common.zsh`) and calls `clang` by name. The compiler version and
  SDK come from the build environment and are not pinned. SwiftRip-Tools'
  `REPO_AGENTS.md` says to record the versions actually used for each artifact
  build.

## Commands

None. This repository defines no SwiftRip build, test, or release commands.
`fahlman/SwiftRip-Tools` builds, verifies, packages, and publishes libdvdcss
from the tag and commit pinned in its `Scripts/build-libdvdcss.zsh`.

## Checks

There are no required checks and no GitHub Actions workflows, because nothing is
built or published from this repository's own automation. GitHub does not run
`.gitlab-ci.yml`.

## Modules

- `src/` is the library; its public headers are in `src/dvdcss/`.
- `test/` holds VideoLAN's test programs, `doc/` the documentation setup, and
  `package/` the cross-compilation files.

## Tools

None, because there are no commands here. SwiftRip-Tools' `REPO_AGENTS.md`
records the tools its build needs.

## Releases

- Version tags follow `swiftrip-libdvdcss-<version>`, such as
  `swiftrip-libdvdcss-1.6.0`.
- `Scripts/sync-upstream-sources.zsh` in `fahlman/SwiftRip-Tools` creates and
  pushes the version tags here. SwiftRip-Tools' `Upstream Updates` workflow can
  run it. Neither creates a GitHub release here.
- This repository has no switch for that path. fahlman/SwiftRip-Tools#22 records
  it, with the switches proposed there.
- No release process is recorded as approved for this repository.

## Project rules

- GitHub rules block deleting or force-pushing `swiftrip-*` branches, and
  deleting or moving any tag. Branch protection blocks deleting or force-pushing
  `master`.
- Report security problems as `SECURITY.md` says. GitHub private vulnerability
  reporting is enabled.

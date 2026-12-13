# SwiftRip-libdvdcss — Repository Instructions

Read the shared `AGENTS.md` first. The GitHub repository is
`fahlman/SwiftRip-libdvdcss` (public, GPL-2.0, see `COPYING`).

## Purpose

This repository holds SwiftRip's pinned copies of VideoLAN's libdvdcss source,
taken from `https://code.videolan.org/videolan/libdvdcss.git`. The library
source, `README.md`, `INSTALL`, `NEWS`, and `.gitlab-ci.yml` are VideoLAN's.
`AGENTS.md`, `CLAUDE.md`, and this file are SwiftRip's, and are only on
`master`.

## Refs

- `swiftrip-libdvdcss-<version>` tags point at the unchanged VideoLAN commit for
  that release.
- `master` is the default branch. `swiftrip-1.5.0` is the branch for the 1.5.0
  pin.
- GitHub rules block deleting or force-pushing `swiftrip-*` branches, and
  deleting or moving any tag.
- `Scripts/sync-upstream-sources.zsh` in `fahlman/SwiftRip-Tools` creates and
  pushes the version tags here. SwiftRip-Tools' `Upstream Updates` workflow can
  run it.

## Layout

- `src/` is the library; its public headers are in `src/dvdcss/`.
- `test/` holds VideoLAN's test programs, `doc/` the documentation setup, and
  `package/` the cross-compilation files.

## Build, test, and release

- This repository defines no SwiftRip build, test, or release commands.
  `fahlman/SwiftRip-Tools` builds, verifies, packages, and publishes libdvdcss
  from the tag and commit pinned in its `Scripts/build-libdvdcss.zsh`.
- There are no required checks and no GitHub Actions workflows, because nothing
  is built or published from this repository's own automation. GitHub does not
  run `.gitlab-ci.yml`.

## Toolchain and platforms

- Language: C (`c_std=c17`), built with Meson 0.60.0 or newer, as `meson.build`
  declares. Swift language mode: not applicable.
- Compiler, SDK, and minimum macOS are not set here. SwiftRip-Tools' current
  arm64 build sets an explicit minimum macOS (`SWIFTRIP_TOOLS_MIN_MACOS` in its
  `Scripts/lib/common.zsh`) and calls `clang` by name. The compiler version and
  SDK come from the build environment and are not pinned. SwiftRip-Tools'
  `REPO_AGENTS.md` says to record the versions actually used for each artifact
  build.

## Security

There is no `SECURITY.md`, so the shared rule applies: tell Ryan directly.
GitHub private vulnerability reporting is enabled.

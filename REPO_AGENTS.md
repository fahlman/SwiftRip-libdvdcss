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
- `swiftrip-1.5.0` is a branch left over from the 1.5.0 pin, at the same commit
  as that version's tag. No SwiftRip project uses it, and newer versions get
  only a tag.
- `AGENTS.md`, `CLAUDE.md`, `SECURITY.md`, and this file are SwiftRip's, and are
  only on `master`. Everything else is VideoLAN's.

## Toolchain

- Language: C (`c_std=c17`), built with Meson 0.60.0 or newer, as `meson.build`
  declares. Swift language mode: not applicable.
- Compiler, SDK, and minimum macOS are not set here. SwiftRip-Tools'
  `REPO_AGENTS.md` says how its build handles each.

## Commands

None. This repository defines no SwiftRip build, test, or release commands.
`fahlman/SwiftRip-Tools` builds, verifies, packages, and publishes libdvdcss
from the tag and commit it pins.

## Checks

There are no required checks and no GitHub Actions workflows, because nothing is
built or published from this repository's own automation. GitHub does not run
`.gitlab-ci.yml`.

What each kind of change needs:

- **`REPO_AGENTS.md` or `SECURITY.md`:** `git diff --check <base>...HEAD`, and
  each changed statement compared with what it describes: this repository's
  refs, files, and GitHub settings, or SwiftRip-Tools. Nothing to build.
- **The `AGENTS.md` or `CLAUDE.md` link:** the checkout verification in
  AgentGuidelines' `README.md`.
- **A new version tag:** its commit is the one VideoLAN's tag for that release
  points at. `git ls-remote` on both repositories shows this; VideoLAN's tags
  are annotated, so compare the commit on the `^{}` line. SwiftRip-Tools' build
  checks the tag's commit against its own pin.
- **VideoLAN's files on `master`:** nothing here builds or tests them, and
  SwiftRip-Tools' build doesn't cover them, because it builds a tag.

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
- SwiftRip-Tools' source sync creates and pushes the version tags here. It runs
  by hand or from the `Upstream Updates` workflow there. Neither way creates a
  GitHub release here.
- This repository has no switch for that path. fahlman/SwiftRip-Tools#22 records
  it, with the switches proposed there.
- The only GitHub release here is for the older 1.5.0 pin, although GitHub marks
  it as the latest. SwiftRip-Tools' pin says which version is in use.
- No release process is recorded as approved for this repository.

## Project rules

- GitHub rules block deleting or force-pushing `swiftrip-*` branches, and
  deleting or moving any tag. Branch protection blocks deleting or force-pushing
  `master`.
- Report security problems as `SECURITY.md` says. GitHub private vulnerability
  reporting is enabled.

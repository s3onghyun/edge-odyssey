# Contributing

Thanks for looking! This is a small one-person project, so small, focused changes are the
easiest to review. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md), and report
security problems privately as described in [SECURITY.md](SECURITY.md), not in an issue.

## Start here

1. Pick an issue from the
   [good first issue list](https://github.com/s3onghyun/edge-odyssey/issues?q=is%3Aopen+label%3A%22good+first+issue%22)
   (small, no design decisions) or the
   [help wanted list](https://github.com/s3onghyun/edge-odyssey/issues?q=is%3Aopen+label%3A%22help+wanted%22)
   (bigger). Each says which files to touch, how to run it and when it is done.
2. Comment on the issue to claim it; the maintainer assigns it to you. An assigned issue is taken,
   so pick another or ask in it. For something without an issue, open one first unless it is a
   typo-sized fix.
3. Open a pull request that says `Fixes #<number>`.

## Good first contributions

- **Translations.** The Japanese and Simplified Chinese texts (in the app and in
  [`README.ja.md`](README.ja.md) / [`README.zh-CN.md`](README.zh-CN.md)) are AI-assisted
  ([#14](https://github.com/s3onghyun/edge-odyssey/issues/14),
  [#15](https://github.com/s3onghyun/edge-odyssey/issues/15)). Every string in the app is one
  `L.t(en, ko, ja, zh)` call where it is used in `Sources/`: find it by its English text
  (`grep -rn "Check for updates" Sources/`), change only your language's argument and keep any
  `\(...)` interpolation. `./test.sh` fails on a missing, empty or wrong-script translation. Not
  sure? Open a
  [translation issue](https://github.com/s3onghyun/edge-odyssey/issues/new?template=translation.yml).
- **Bug reports** with your macOS version, your Mac, and what you expected:
  [bug report](https://github.com/s3onghyun/edge-odyssey/issues/new?template=bug.yml).
- **Docs:** typos, unclear install steps.

## Setup and tests

The app, its tests and its build need macOS 13 or later with the Command Line Tools
(`xcode-select --install`); no Xcode project is needed.

```sh
./test.sh       # Swift Testing (Tests/MotionTests), then the hook script tests (Tests/hook-tests.sh)
./build.sh      # -> build/Edge Odyssey.app (universal; ARCHS=arm64 or ARCHS=x86_64 builds one, faster)
EDGE_ODYSSEY_BUNDLE_ID=app.edgeodyssey.dev ./build.sh   # a copy that keeps its settings apart from your everyday one
"build/Edge Odyssey.app/Contents/MacOS/EdgeOdyssey" --lang ja   # run it in one language (en, ko, ja, zh, or pseudo for long strings)
```

**Without a Mac** you can still fix translations and docs: edit the text and open the pull
request, and CI runs the tests and the build for you. `sh Tests/hook-tests.sh` (the hook scripts
under `hooks/`) also runs on Linux.

**What CI does on your pull request.** `.github/workflows/ci.yml` runs on `macos-15`: `./test.sh`,
`./build.sh` with a separate bundle id, then checks that the executable is universal and its
signature is valid. A fork's run gets no secrets and a read-only token. A first-time contributor's
run starts once the maintainer approves it, so a waiting check is normal.

## Code

- `./test.sh` and `./build.sh` must both pass.
- Keep the app local-only: no analytics, and no new network requests without discussing them in
  an issue first.
- Motion should stay in the render server (Core Animation); the app wakes only at corners and
  state changes.
- New UI text is one `L.t(en, ko, ja, zh)` call with all four languages.
- One topic per pull request, with what changed and why in the
  [template](.github/pull_request_template.md). User-visible changes get a line in
  [`CHANGELOG.md`](CHANGELOG.md) (the maintainer can add it).

## Art

The code is MIT. The characters and everything under `assets/` are not (see
[`assets/LICENSE`](assets/LICENSE)), so please don't send new art or modified sprites as a pull
request; open an issue to discuss the idea instead. Episode ideas from the Odyssey are welcome.

## AI-assisted contributions

Welcome, as long as you have read and tested what you submit. This project itself is written with
AI coding assistants (see [`PROVENANCE.md`](PROVENANCE.md)).

## Maintainers

How releases are signed, notarized and protected, and why CI is set up as it is:
[`docs/MAINTAINERS.md`](docs/MAINTAINERS.md) and [`docs/release.md`](docs/release.md).

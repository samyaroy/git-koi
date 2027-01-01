# Changelog

Notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Every language in a repository colors the koi, not only its main one. Each
  repository still has one vote, split across its languages by bytes of code.
- The koi swims laps of a circle on Mondays and a D-loop on every other day:
  over the top of a dome, a turn down, straight back across the middle, and a
  turn up into the dome again. `select_route` chooses the route from the
  observation date, `calculate_swim_pose` and `render_swim_frame` take it, and
  the `git-koi render` caption names it.
- Rest and surface feeding swim one slow lap in twelve seconds, and deep rest
  glides one in sixteen, instead of hovering in place. Their depth, water-blue
  tint, fins, gulps, feeding, and fin flicks keep their old rhythm.

### Fixed

- When GitHub's contribution calendar leaves out a day or reports one twice,
  `git-koi collect` says so and asks to try again, instead of naming a repair
  only the author of a snapshot file can make (#56).

## [1.0.2] - 2026-10-31

### Fixed

- `git-koi collect` requests again any contribution days GitHub leaves out of an
  answer, instead of failing with "missing contribution date". GitHub left out
  days for some accounts whose history crosses a February 29 (#52).

## [1.0.1] - 2026-10-28

### Changed

- The Action is listed as `git-profile-koi`, since a GitHub user already holds
  the name `git-koi`, and its description fits the Marketplace limit.

## [1.0.0] - 2026-10-28

### Added

- `git-koi collect`, which gathers an account's public snapshot through the
  GitHub CLI, and `--help` and `--version` on the command.
- `git-koi render`, which draws the day's koi as a looping GIF, a still PNG, and
  a preview page, in six bodies.
- A GitHub Action that downloads the release binary and runs both inside a
  profile repository's workflow.
- The `git-koi` library: account history, koi development, behavior, motion,
  markings, rendering, and encoding.

[Unreleased]: https://github.com/yalongwastaken/git-koi/compare/v1.0.2...HEAD
[1.0.2]: https://github.com/yalongwastaken/git-koi/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/yalongwastaken/git-koi/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/yalongwastaken/git-koi/releases/tag/v1.0.0

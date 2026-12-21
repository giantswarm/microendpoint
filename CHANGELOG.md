# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Update the architect orb to v10.21.0, so the nancy scan checks only the modules the packages use.
- Update `golang.org/x/net` to v0.64.0, in the `replace` directive too, to fix known vulnerabilities. This needs Go 1.26.

## [1.1.2] - 2025-02-20

- Dependency updates

## [1.1.1] - 2025-01-09

- Dependency updates

## [1.1.0] - 2023-11-09

### Changed

- Upgrade to Go 1.20
- Upgrade github.com/giantswarm/versionbundle v0.2.0 to v1.1.0
- Upgrade github.com/giantswarm/micrologger v0.5.0 to v1.1.1
- Upgrade github.com/giantswarm/microerror v0.2.0 to v0.4.1

## [1.0.0] - 2021-12-14

### Changed

- Upgrade to Go 1.17
- Upgrade github.com/giantswarm/versionbundle v0.2.0 to v1.0.0
- Upgrade github.com/giantswarm/micrologger v0.5.0 to v0.6.0
- Upgrade github.com/giantswarm/microerror v0.2.0 to v0.4.0
- Upgrade giantswarm/architect 0.8.3 to 4.8.1

## [0.2.0] 2020-03-23

### Changed

- Switch from dep to Go modules.
- Use architect orb.



## [0.1.0] 2020-03-18

### Added

- First release.



[Unreleased]: https://github.com/giantswarm/microendpoint/compare/v1.1.2...HEAD
[1.1.2]: https://github.com/giantswarm/microendpoint/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/giantswarm/microendpoint/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/giantswarm/microendpoint/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/giantswarm/microendpoint/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/giantswarm/microendpoint/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/microendpoint/releases/tag/v0.1.0

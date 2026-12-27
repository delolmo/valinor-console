# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [2.8.0] - 2026-12-27

### Security

- Require PHP 8.4.29 or later on 8.4, 8.5.14 or later on 8.5 and 8.6.1 or later on 8.6, the 2026-12-17 security releases.
- Require `cuyz/valinor` 2.8.1 or later, the release fixing GHSA-q5qq-3rwr-cmp5 (key collision check bypassed depending on key order).

## [2.7.0] - 2026-12-10

### Security

- Require PHP 8.4.28 or later on 8.4 and 8.5.13 or later on 8.5, the 2026-11-19 security releases.

### Changed

- Require `symfony/console` 8.1 or later.
- CI also runs on PHP 8.6.

### Fixed

- `InputSource` yields string keys as its `IteratorAggregate<string, mixed>` type promises, also for numeric option or argument names, which PHP stores as int keys. An argument now also wins over an option whose numeric name collides with it, where it used to be appended under a new index.

## [2.6.2] - 2026-10-29

### Changed

- The package description and keywords say what the package does, mapping console arguments and options to typed objects, so it is easier to find on Packagist.

## [2.6.1] - 2026-10-27

### Changed

- Same code as 2.6.0, republished from a history without the `.claude/` directory. 2.6.0 is withdrawn: its tag was moved after Packagist published it, and Packagist keeps published versions immutable.
- `.claude/` is ignored.

## [2.6.0] - 2026-10-27 [YANKED]

### Security

- Require PHP 8.4.27 or later on 8.4 and 8.5.12 or later on 8.5, the releases fixing CVE-2026-109618 and CVE-2026-109619.

### Changed

- Require `cuyz/valinor` 2.6 or later.
- `composer.json` declares the MIT license the package already shipped under.

### Fixed

- The README example used a wrong namespace, a syntax error and `enableFlexibleCasting()`, which Valinor 2 removed in favour of `allowScalarValueCasting()`.

## [2.3] - 2026-03-20

- Last release before this changelog.

[Unreleased]: https://github.com/delolmo/valinor-console/compare/2.8.0...HEAD
[2.8.0]: https://github.com/delolmo/valinor-console/compare/2.7.0...2.8.0
[2.7.0]: https://github.com/delolmo/valinor-console/compare/2.6.2...2.7.0
[2.6.2]: https://github.com/delolmo/valinor-console/compare/2.6.1...2.6.2
[2.6.1]: https://github.com/delolmo/valinor-console/compare/2.3...2.6.1
[2.3]: https://github.com/delolmo/valinor-console/releases/tag/2.3

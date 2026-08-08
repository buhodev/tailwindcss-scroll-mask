# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.5] - 2026-08-08

### Fixed

- Scroll masks silently disappeared when the consuming app minified its CSS
  with a shorthand-merging minifier (e.g. lightningcss, the Vite default).
  The minifier folds `animation-timeline` into the preceding `animation`
  shorthand, but the shorthand only *resets* `animation-timeline` — the merged
  declaration is invalid and the whole scroll-driven animation drops. Every
  `animation-timeline` declaration now goes through a
  `--tw-scroll-mask-timelines` custom property (registered once via `@property`), which shorthand merging
  cannot fold.

### Changed

- The shared animation set and timeline list are declared once as registered
  custom properties (`--tw-scroll-mask-animations`, `--tw-scroll-mask-timelines`)
  instead of being repeated in every utility.

## [0.0.4] - 2026-07-19

### Changed

- Gated `mask-image` behind `@supports (animation-timeline: scroll())` and
  `prefers-reduced-motion`, so browsers without scroll-driven animations (and
  users preferring reduced motion) get unmasked scrolling instead of a stuck
  fade.

## [0.0.3] - 2026-04-20

### Fixed

- License badge URL in the README.

## [0.0.2] - 2026-04-20

### Fixed

- Demo link in the README.

## [0.0.1] - 2026-04-20

### Added

- Initial release: scroll-driven edge fade utilities for Tailwind CSS v4.

[0.0.5]: https://github.com/buhodev/tailwindcss-scroll-mask/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/buhodev/tailwindcss-scroll-mask/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/buhodev/tailwindcss-scroll-mask/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/buhodev/tailwindcss-scroll-mask/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/buhodev/tailwindcss-scroll-mask/releases/tag/v0.0.1

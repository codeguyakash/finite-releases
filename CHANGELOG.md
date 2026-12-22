# Changelog

All notable changes to **Finite** for macOS and its website are documented in this file.

## [v1.0.5](https://github.com/codeguyakash/finite-releases/releases/tag/v1.0.5) — 2026-12-22

### Changed
- fix: remove verify-tag flag from release workflow GitHub release step
- feat: add linting workflow with Makefile and refactor settings decoding
- style: remove trailing whitespace in CountdownSettings.swift
- style: remove extraneous newline in CountdownSettings.swift
- refactor: format code and simplify date calculation in CountdownSettings
- ci: improve github actions workflows and code signing robustness
- Notification Added
- refactor: remove redundant documentation comments across codebase
- feat(site): add smooth open/close animation to FAQ accordion
- fix(site): remove Coffee icons from navbar, keep only Heart + Sponsor
- feat(site): add dedicated /sponsor page with full notarization details
- feat(site): add hover tooltips for Buy Me a Coffee and GitHub Sponsors in navbar
- fix(site): group Coffee and pink Sponsor links closely in one div
- fix(site): show Coffee icon-only and Sponsor with pink heart in navbar
- feat(site): show both Buy Me a Coffee and pink Sponsor links in navbar
- feat(site): add Sponsor link with pink heart to navbar
- fix(site): match navbar download button style and radius with primary CTAs
- feat(site): add Help Finite get notarized support section

---

## [v1.0.2](https://github.com/codeguyakash/finite-releases/releases/tag/v1.0.2) — 2026-12-17

### Added
- Clickable app icon + `FINITE` header in the menu bar popover linking directly to `tryfinite.codeguyakash.in`.
- **Check Latest Version** button in Settings opening the latest release page.
- Step-by-step macOS `/install` guide on the website with System Settings → Privacy & Security screenshots.

### Changed
- Compacted menu bar popover and Settings layout (`360px` width) to remove extra empty spacing.

---

## [v1.0.1](https://github.com/codeguyakash/finite-releases/releases/tag/v1.0.1) — 2026-12-16

### Added
- Full macOS app icon resolution set (`16×16` through `1024×1024`) in `AppIcon.appiconset` for crisp rendering across Finder, Dock, and Spotlight.
- Interactive Hourglass Sand Simulator, Small & Medium desktop widget previews, and Questions (FAQ) section on the website.

### Fixed
- Zero-CLS tab transitions, eager image decoding, and direct numeric lifespan entry on the web countdown.

### Changed
- Updated Finite macOS app icon and website to the forced light warm-stone editorial theme.

---

## [v1.0.0](https://github.com/codeguyakash/finite-releases/releases/tag/v1.0.0) — 2026-12-16

### Added
- Native macOS WidgetKit extension (`FiniteWidget`) supporting `systemSmall` and `systemMedium` desktop widgets.
- Shared App Group `UserDefaults` storage (`group.com.codeguyakash.Finite`) so settings sync automatically between the menu bar app and desktop widgets.
- Five menu bar display formats: **Days & Time**, **Full Units**, **Total Days Only**, **Years & Days**, and **Colon Separated**.
- Launch at system startup support via Apple `SMAppService`.

### Fixed
- Fixed menu bar horizontal width shifting every second by rendering countdown text into a fixed-width tabular template image.

### Changed
- Renamed Xcode project and target to `Finite.xcodeproj` and organized shared models.

---

## v0.1.0 — 2026-11-14

### Added
- Menu bar countdown with no Dock icon (`LSUIElement`) updating every second.
- Popover displaying remaining years, months, days, hours, minutes, seconds, lifespan stats, and target date.
- Configurable date of birth, optional birth time, and assumed lifespan persisted locally in `UserDefaults`.

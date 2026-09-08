# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- License changed from MIT to AGPL-3.0-or-later.
- Installer command uses an explicit branch ref and PowerShell 5.1 compatible hashing.

### Added
- CONTRIBUTING guide and DCO 1.1 sign-off requirement.

## [2.0.2] - 2026-08-16

### Fixed
- Uninstall script targets only the Ghostlist install directory and shortcut.
- Legacy ProgramFixer name leftovers removed; executable identity metadata completed.

### Changed
- Winget manifest updated with the v2.0.1 installer hash.

## [2.0.1] - 2026-08-15

### Fixed
- Shortcut targets stored in the ANSI code page are decoded correctly, so Turkish and other non-ASCII paths are no longer misread.
- Shortcut encoding tests no longer depend on the machine code page.

### Changed
- Winget manifest updated with the real v2.0.0 installer hash.

## [2.0.0] - 2026-08-15

### Changed
- Project renamed from ProgramFixer to Ghostlist.
- The old pass/fail check is replaced with evidence-based confidence scoring; every finding lists its observations and weights.
- Backup format changed; backups taken by version 1 are migrated on first launch.
- UI rebuilt around categories, an evidence panel and an instant TR/EN language switch.
- Docs and packaging rewritten for the new name.

### Added
- Scan categories widened from uninstall entries to six: uninstall entries, shortcuts, startup entries, scheduled tasks, leftover folders and MSIX packages.
- MSI and MSIX orphan detection.
- Scriptable CLI (`ghostlist scan`, `fix`, `restore`) with JSON output and dry-run.
- System restore point request before bulk fixes.
- Backup catalog, operation history and a backups screen.
- Parallel provider scans with cancellation and progress.
- Report export and an offline diagnostics bundle.
- Update notification, winget manifest, installer download verification and release automation.

### Fixed
- Correctness gaps found during the rename.

## [1.0.0] - 2026-08-13

### Added
- Initial release as ProgramFixer: detection and removal of broken Windows uninstall entries with backups.

[Unreleased]: https://github.com/Teknesyum/Ghostlist/compare/v2.0.2...HEAD
[2.0.2]: https://github.com/Teknesyum/Ghostlist/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/Teknesyum/Ghostlist/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/Teknesyum/Ghostlist/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/Teknesyum/Ghostlist/releases/tag/v1.0.0

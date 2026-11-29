# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased](https://github.com/jaredszajkowski/arch-sync/compare/v0.1.0...HEAD)

### Added

- Post-install notes: a `config/package-notes/<package>.txt` file is displayed once, right after that package is installed by `install-packages.sh` or `install-aur-packages.sh`.

### Changed

### Deprecated

### Removed

### Fixed

### Security

## v0.1.0 - 2026-11-18

### Added

- Mirrorlist sync to `/etc/pacman.d/mirrorlist` and `pacman.conf` sync to `/etc/pacman.conf`.
- Official package installation via `pacman` and AUR package installation via `yay`, skipping packages already installed.
- Package removal with any unneeded dependencies, with failures logged as warnings and skipped instead of aborting the run.
- Directory removal with interactive confirmation.
- Linking of selected home directories and files into the Dropbox sync directory, skipping with a warning any entry that already resolves through a linked parent.
- `@hostname` tags in list files to scope entries to specific machines.
- Deduplication of package lists (within-file and install-vs-remove), skipping entries with `@hostname` tags.
- Alphabetical sorting of package lists after each run, preserving header comments and inline comments/tags.
- Orchestrator `src/arch-sync.sh` plus one standalone, independently runnable script per step under `src/`.
- Configuration files under `config/`.

**Full Changelog**: https://github.com/jaredszajkowski/arch-sync/commits/v0.1.0

# Changelog

All notable changes to this project will be documented in this file.

This project follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.2]

### Added

- Added a new Dark Mode editor tool for avatar light cleanup workflows.
  - Scans the selected `VRCAvatarDescriptor` for removable dynamic scene lights.
  - Detects supported VRCFury haptic socket and DPS tip light settings and lets you disable only the selected entries.
  - Applies changes with Unity undo support so avatar edits can be reverted from the editor.

### Changed

- Bumped the Unity package version to `1.0.2` for the latest release.

## [1.0.1]

### Added

- README and package usage documentation updates are now tracked in release notes.
- Included VPM listing URL as a markdown link in README documentation.

### Changed

- VCC/VPM listing generation now uses the repository-root `source.json` when rebuilding listing metadata.
- VPM listing configuration now includes source metadata for banner and listing generation.
- VPM banner subtitle wording has been generalized and updated for broader readability.

### Fixed

- Refined and updated VPM page banner copy.

## 1.0.0

Initial standalone release of VRC Unity Dev Tools.

### Added (1.0.0)

- Extracted the tools into a standalone Unity package from AvatarSettingsManager-Lite.
- Split the editor code into the `Staples.DevTools.Editor` assembly.
- Added a project binding inspector that logs manifest and embedded package bindings for the current Unity project.
- Added a local or embedded package switcher for VCC-style package workflows across discovered VRChat projects.
- Added a synced expression parameter inspector for reviewing which avatar parameters are actually network synced and how much sync they use.

[Unreleased]: https://github.com/VRC-Staples/VRCUnityDevTools/compare/1.0.2...HEAD
[1.0.2]: https://github.com/VRC-Staples/VRCUnityDevTools/compare/1.0.1...1.0.2
[1.0.1]: https://github.com/VRC-Staples/VRCUnityDevTools/releases/tag/1.0.1

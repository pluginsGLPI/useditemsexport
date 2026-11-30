# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

<<<<<<< HEAD
## [2.7.1] - 2026-11-03

### Added

- Add Transifex translations link to README
=======
## [UNRELEASED]

### Fixed

- Faster display of the user's exports tab, now paginated, for users with many exports

## [2.6.5] - 2026-11-03
>>>>>>> 2b9a3a3 (Perf: paginate the exports tab of the user (#162))

### Fixed

- Fix duplicated custom assets in the export, including trashed assets and templates
- Fix SQL error on export generation for a user without a default entity

## [2.7.0] - 2026-10-06

### Added

- GLPI 12 compatibility

### Fixed

- Fix "Access Denied" on export generation caused by `User::getEntityID()` always returning -1
- CI: fix Psalm cache directory, drop the stray `glpi-project/tools` composer dependency, declare a unique composer autoloader suffix

## [2.6.3] - 2026-08-04

### Fixed

- Fix missing entity check when purging an export record

## [2.6.2] - 2026-05-12

### Fixed

- Fix error with wrong initialization of `total_count`

## [2.6.1] - 2025-12-22

### Added

- Custom Asset compatibility
- Fix PDF export error with missing `total_count`

## [2.6.0] - 2025-09-24

### Added

- GLPI 11 compatibility

## [2.5.2] - 2024-07-08

### Fixed

- Prevent logo display issue.

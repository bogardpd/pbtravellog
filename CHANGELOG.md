# Changelog

## [Unreleased]

### Added

- Added `validate` command to validate travel log data.
- Added `aircraft_family_fid` column to Aircraft Types.

### Removed

- Removed `category` and `family` column from Aircraft Types.

## [0.7.0]

### Added

- Added `init` command to set up empty GeoPackage files.
- Added `export flights` command to export GeoJSON flight route geometry.

### Changed

- Moved milestones to a browser page and removed `report milestones` command.
- Routes are now bidirectional. All flights between the same pair of airports in either direction are now considered the same route.

### Removed

- Removed routes table from flight log. (The GeoPackage routes table is unnecessary now that routes can be exported using the `export flights` command.)
- Removed `refresh routes` command.

## [0.6.0]

### Added

- Added Index Years and Show Year views to browser.
- Added cards to all browser Show views.
- Added Mapbox maps to multiple views.

### Changed

- Changed `run` command to `browse`.

### Removed

- Removed breadcrumbs.

## [0.5.0]

### Added

- Added purpose field to Show Flight.
- Added flight distance and duration totals to flight tables.
- Added flight distance to show flight.
- Added style guide to documentation.
- Added `--output` option to `index tails`.

### Changed

- Sorted Index Trips from newest to oldest.
- Refactored travel log browser classes and methods.
- Moved airport visit count from `show airport` command to browser Show Airport view.

## [0.4.0]

### Added

- Added Trips views to travel log browser.

### Changed

- `run` now uses a [Flask](https://flask.palletsprojects.com/en/stable/) backend instead of a static site.

### Removed

- Removed `build` command. Building is no longer necessary because Flask builds pages when they’re requested.
- Removed `PBTRAVELLOG_HTML_PATH` environment variable, as we no longer need a directory for static HTML files.

## [0.3.0]

### Added

- Merged [PBFlightLog](https://github.com/bogardpd/pbflightlog) functionality into PBTravelLog.
- Added `build` and `run` command to build and launch static HTML.

## [0.2.0]

### Added

- Added GeoPackage output to `extract-photo-metadata`.

## [0.1.0]

### Added

- Initial release of PBTravelLog.
- `extract-photo-metadata` command for getting metadata from a directory of photos.
- Initial documentation.
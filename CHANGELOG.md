# Changelog

All notable changes to this dataset will be documented in this file.

The format is based on Keep a Changelog, and this project adheres to Semantic Versioning for dataset releases.

## [Unreleased]
### Added
- Added 011 Stage product metadata (published specifications).
- Added 011 Stage cardioid frequency-response CSV and PNG, digitized from the published chart.

### Changed
- (Add upcoming changes here)

### Fixed
- (Add upcoming changes here)

## [1.2.3] - 2026-12-23
### Fixed
- Corrected the 011 FET dimensions to 91 x 19 mm and weight to 76 g.
- Corrected the 1973 output impedance to 150 ohm, self-noise to 18 dBA and length to 100 mm.
- Corrected The Launcher Deluxe input to a combined XLR/TRS connector.
- Rebuilt the flat NDJSON distribution.

## [1.2.2] - 2026-09-29
### Fixed
- Corrected the 023 Bomblet and 023 MALFA classification to large-diaphragm condenser.
- Rebuilt the flat NDJSON distribution to include the corrected 023-series metadata.

## [1.2.1] - 2026-09-29
### Changed
- Clarified the Silver 17 frequency-response scale as digitized source-chart values without zero normalization.
- Aligned metadata and CSV validators with the current schema and strengthened asset and numeric checks.
- Consolidated dataset validation into one GitHub Actions workflow.
- Updated citation metadata for dataset version 1.2.1.

### Fixed
- Corrected display names and frequency-response image classification in the flat NDJSON distribution.
- Corrected documentation paths, capitalization, and modular-capsule wording.
- Corrected the 023 Bomblet README filename and the duplicated CSV extension for the 1973 model.

## [1.2.0] - 2026-09-28
### Added
- Structured metadata and index entries for the SOYUZ Silver 17 microphone.
- Cardioid frequency response chart and digitized CSV data for the SOYUZ Silver 17 microphone.

### Changed
- Updated repository documentation and schema references for Silver 17.
- Rebuilt the flat NDJSON distribution with the Silver 17 metadata and measurement assets.

## [1.1.0] - 2026-02-19
### Added
- Published electrical and physical specifications for individual models where available.
- Published frequency range fields.

### Changed
- Rebuilt `dist/models_flat.ndjson` to keep the ingestion dataset in sync.
- Added only optional fields, with no breaking schema changes.

## [1.0.0] - 2026-01-15
### Added
- Initial public release of the SOYUZ Microphones open product dataset.
- Structured metadata (`metadata.json`) for microphones and microphone preamplifiers.
- Relative frequency response data in CSV and PNG formats (where available).
- Machine-readable index files for automated navigation.
- Licensing (CC BY 4.0) and citation metadata (`CITATION.cff`).

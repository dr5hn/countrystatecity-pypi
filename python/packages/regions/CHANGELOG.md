# Changelog

## [3.1.2] - 2026-12-27

### Changed

- Refresh the pinned upstream export, notices and release provenance.

## [3.1.1] - 2026-12-21

### Changed

- Refresh the pinned upstream export, notices and release provenance.

## [3.1.0] - 2026-11-04

### Added

- County-source checksum and record count in the shared release provenance; no public API changes in this distribution.

### Changed

- Advance the seven offline packages together; the API client remains independently versioned at 0.2.1.

## [3.0.1] - 2026-11-04

### Changed

- Refresh the offline snapshot from immutable upstream v5.2.0-export.1, including updated source notices and checksummed release provenance.
- Snapshot totals: 250 countries, 5,327 states, 156,169 cities and 728,556 postcode/locality records across 117 countries.
- Publish using isolated builds, PyPI Trusted Publishing and attestations; API client version remains unchanged.

## [3.0.0] - 2026-10-29

### Changed

- Update the offline package set to pinned upstream v5.0.0-export.1, with source notices and release provenance.
- This is a major data migration: upstream removes or repairs IDs. Review the upstream v5 migration files before updating stored references.
- Countries supports cities with null state links and retains population reference years. Postal codes are refreshed from the same export.

All notable changes to `countrystatecity-regions` will be documented in this file.

## [2.0.1] - 2026-10-12

### Changed
- Updated data from upstream database (PR #23)

## [1.0.1] - 2026-08-11

### Documentation
- Added a tracked path from the offline package to the freemium production API
- Added a migration guide and secure API-key guidance
- Corrected packaged data counts and broken default-branch project links

## [1.0.0] - 2026-08-08

### Added
- Initial release
- `CountryRegion` Pydantic model with region, subregion, and country association
- `get_all_regions()` — retrieve all 250+ country-region entries
- `get_region_by_country(country_code)` — lookup region/subregion by ISO2 country code
- `get_countries_by_region(region)` — get all countries in a region (e.g., "Asia")
- `get_countries_by_subregion(subregion)` — get all countries in a subregion (e.g., "Southern Asia")
- `get_all_region_names()` — list distinct region names
- `get_all_subregion_names(region=None)` — list distinct subregion names, optionally filtered by region
- `search_regions(query)` — case-insensitive search across country name, code, region, and subregion
- Python 3.8–3.12 support
- Full type hints and mypy strict mode compliance
- PEP 561 `py.typed` marker

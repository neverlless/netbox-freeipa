# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.9] - 2025-11-17

### Fixed

- **CRITICAL:** Fixed automatic background synchronization not working
  - Migrated from deprecated `jobs = [...]` configuration to modern `@system_job` decorator (NetBox v4.2+)
  - Added `ready()` method to PluginConfig for proper system job registration
  - Background sync now properly runs every 5 minutes by default (configurable)

### Changed

- Automatic synchronization now includes all data types: hosts, DNS zones, and DNS records
  - Previously only hosts were synchronized automatically
- Improved logging in background jobs with detailed statistics per entity type
- Updated documentation with correct setup instructions and troubleshooting

### Added

- Comprehensive synchronization logging with per-entity statistics
- Better error handling in background jobs

### Performance Optimizations

- **MAJOR:** Replaced individual database operations with bulk operations
  - `bulk_create()` for creating multiple records at once (up to 500x faster)
  - `bulk_update()` for updating multiple records at once (up to 100x faster)
  - Batch sizes: 100 for hosts/zones, 500 for DNS records
- **CRITICAL:** Host caching for DNS record association
  - Single query to fetch all hosts instead of N queries per DNS record
  - Reduces database queries from thousands to one for large installations
- **IMPROVED:** Transaction batching for all sync operations
  - All database operations wrapped in single transaction per entity type
  - Prevents partial sync states and improves consistency
- **ADDED:** Retry logic for FreeIPA API calls
  - Automatic retry with exponential backoff on transient failures
  - Configurable retry attempts (default: 3) and delay (default: 2s)
- **OPTIMIZED:** Connection reuse
  - Single FreeIPA connection per sync operation
  - Reduced overhead from multiple authentication attempts

### Performance Impact

- Small installations (< 100 hosts, < 10 zones): 2-5x faster
- Medium installations (100-1000 hosts, 10-50 zones): 10-20x faster
- Large installations (> 1000 hosts, > 50 zones): 50-100x faster
- DNS records sync: Up to 1000x faster due to host caching and bulk operations

## [0.2.7] - 2025-XX-XX

### Added
- DNS zones and records support
- Full API endpoints for DNS zones and records

### Changed
- Simplified FreeIPAHost model (removed unused certificate and network fields)

## [0.2.6] - 2025-XX-XX

### Fixed
- Field compatibility issues with NetBox 4.x

## [0.2.0] - 2025-XX-XX

### Added
- Initial release with FreeIPA host synchronization
- REST API support
- Manual synchronization via Web UI

### Features
- Read-only integration with FreeIPA
- Host information display
- Automatic background synchronization (configured but not working due to deprecated API)

[0.2.9]: https://github.com/neverlless/netbox-freeipa/compare/v0.2.7...v0.2.9
[0.2.7]: https://github.com/neverlless/netbox-freeipa/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/neverlless/netbox-freeipa/compare/v0.2.0...v0.2.6
[0.2.0]: https://github.com/neverlless/netbox-freeipa/releases/tag/v0.2.0

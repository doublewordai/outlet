# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.11.2](https://github.com/doublewordai/outlet/compare/v0.11.1...v0.11.2) - 2026-12-04

### Other

- pin actions; wait 7 days for new releases ([#112](https://github.com/doublewordai/outlet/pull/112))

## [0.11.1](https://github.com/doublewordai/outlet/compare/v0.11.0...v0.11.1) - 2026-10-23

### Fixed

- *(deps)* upgrade OpenTelemetry dependencies ([#108](https://github.com/doublewordai/outlet/pull/108))

### Other

- *(deps)* update rust crate serde_json to v1.0.154 ([#104](https://github.com/doublewordai/outlet/pull/104))
- *(deps)* update rust crate tower-http to v0.7.1 ([#105](https://github.com/doublewordai/outlet/pull/105))
- *(deps)* update rust crate http-body-util to v0.1.5 ([#90](https://github.com/doublewordai/outlet/pull/90))
- *(deps)* update rust crate futures to v0.3.34 ([#95](https://github.com/doublewordai/outlet/pull/95))
- *(deps)* update rust crate serde to v1.0.229 ([#97](https://github.com/doublewordai/outlet/pull/97))
- *(deps)* update rust crate tokio to v1.54.1 ([#57](https://github.com/doublewordai/outlet/pull/57))
- *(deps)* update rust crate anyhow to v1.0.104 ([#96](https://github.com/doublewordai/outlet/pull/96))
- *(deps)* update actions/checkout action to v7 ([#93](https://github.com/doublewordai/outlet/pull/93))
- *(deps)* update rust crate thiserror to v2.0.21 ([#98](https://github.com/doublewordai/outlet/pull/98))

## [0.11.0](https://github.com/doublewordai/outlet/compare/v0.10.0...v0.11.0) - 2026-09-16

### Fixed

- remove lossy request logging dispatcher ([#107](https://github.com/doublewordai/outlet/pull/107))

### Other

- release v0.10.0 ([#103](https://github.com/doublewordai/outlet/pull/103))

## [0.10.0](https://github.com/doublewordai/outlet/compare/v0.9.1...v0.10.0) - 2026-09-02

### Fixed

- *(deps)* [**breaking**] upgrade to opentelemetry 0.32 / tracing-opentelemetry 0.33 ([#102](https://github.com/doublewordai/outlet/pull/102))

## [0.9.1](https://github.com/doublewordai/outlet/compare/v0.9.0...v0.9.1) - 2026-07-17

### Fixed

- *(deps)* update rust crate tower-http to 0.7 ([#80](https://github.com/doublewordai/outlet/pull/80))

### Other

- *(deps)* update rust crate metrics to v0.24.6 ([#69](https://github.com/doublewordai/outlet/pull/69))
- *(deps)* update rust crate serde_json to v1.0.150 ([#77](https://github.com/doublewordai/outlet/pull/77))

## [0.9.0](https://github.com/doublewordai/outlet/compare/v0.8.1...v0.9.0) - 2026-07-17

### Added

- [**breaking**] carry response extensions through to handlers in ResponseData ([#88](https://github.com/doublewordai/outlet/pull/88))

## [0.8.1](https://github.com/doublewordai/outlet/compare/v0.8.0...v0.8.1) - 2026-05-13

### Added

- handle_abandoned hook for client-cancelled requests ([#74](https://github.com/doublewordai/outlet/pull/74))

## [0.8.0](https://github.com/doublewordai/outlet/compare/v0.7.0...v0.8.0) - 2026-03-12

### Added

- [**breaking**] batch dispatch for request handlers ([#64](https://github.com/doublewordai/outlet/pull/64))

### Other

- fix quadratic body chunk concatenation ([#59](https://github.com/doublewordai/outlet/pull/59))

## [0.7.0](https://github.com/doublewordai/outlet/compare/v0.6.1...v0.7.0) - 2026-03-11

### Added

- add trace_id and span_id to RequestData ([#62](https://github.com/doublewordai/outlet/pull/62))

## [0.6.1](https://github.com/doublewordai/outlet/compare/v0.6.0...v0.6.1) - 2026-03-11

### Added

- otel spans ([#58](https://github.com/doublewordai/outlet/pull/58))

## [0.6.0](https://github.com/doublewordai/outlet/compare/v0.5.2...v0.6.0) - 2026-02-25

### Fixed

- make types crate only
- remove handle_request traces as they were empty, and move handle_response to be inside the caller ([#54](https://github.com/doublewordai/outlet/pull/54))

## [0.5.2](https://github.com/doublewordai/outlet/compare/v0.5.1...v0.5.2) - 2026-02-04

### Fixed

- remove recursive spans ([#50](https://github.com/doublewordai/outlet/pull/50))

## [0.5.1](https://github.com/doublewordai/outlet/compare/v0.5.0...v0.5.1) - 2026-02-02

### Other

- update otel version ([#48](https://github.com/doublewordai/outlet/pull/48))
- enforce conventional commits in pr titles ([#46](https://github.com/doublewordai/outlet/pull/46))

## [0.5.0](https://github.com/doublewordai/outlet/compare/v0.4.5...v0.5.0) - 2026-02-02

### Added

- allow trace_ids to be picked up for joint up tracing ([#44](https://github.com/doublewordai/outlet/pull/44))

## [0.4.5](https://github.com/doublewordai/outlet/compare/v0.4.4...v0.4.5) - 2026-01-26

### Other

- Merge pull request #35 from doublewordai/renovate/flamegraph-0.x-lockfile
- Merge pull request #34 from doublewordai/renovate/thiserror-2.x-lockfile
- Merge pull request #36 from doublewordai/renovate/uuid-1.x-lockfile
- *(deps)* update rust crate uuid to v1.20.0
- *(deps)* update rust crate criterion to 0.8
- Merge pull request #24 from doublewordai/renovate/axum-monorepo
- Merge pull request #25 from doublewordai/renovate/tokio-test-0.x-lockfile
- Merge pull request #27 from doublewordai/release-plz-2026-01-07T07-52-39Z

## [0.4.4](https://github.com/doublewordai/outlet/compare/v0.4.3...v0.4.4) - 2026-01-07

### Added

- use JoinSet for concurrent handler execution

### Other

- cargo fmt

## [0.4.3](https://github.com/doublewordai/outlet/compare/v0.4.2...v0.4.3) - 2026-01-07

### Added

- add queue depth metrics

### Other

- Merge pull request #19 from doublewordai/renovate/uuid-1.x-lockfile
- Merge pull request #20 from doublewordai/renovate/bytes-1.x-lockfile
- Merge pull request #14 from doublewordai/renovate/serde_json-1.x-lockfile
- Merge pull request #18 from doublewordai/renovate/tokio-tracing-monorepo
- Merge pull request #15 from doublewordai/renovate/thiserror-2.x-lockfile
- Merge pull request #17 from doublewordai/renovate/tower-http-0.x-lockfile
- Merge pull request #16 from doublewordai/renovate/tokio-util-0.x-lockfile
- Merge pull request #22 from doublewordai/renovate/hyper-1.x-lockfile
- *(deps)* update rust crate hyper to v1.8.1
- *(deps)* update rust crate flamegraph to v0.6.10
- Merge pull request #10 from doublewordai/renovate/anyhow-1.x-lockfile
- *(deps)* update rust crate axum to v0.8.7
- Add renovate.json
- docs

## [0.4.2](https://github.com/doublewordai/outlet/compare/v0.4.1...v0.4.2) - 2025-11-11

### Fixed

- quieten some logs

## [0.4.1](https://github.com/doublewordai/outlet/compare/v0.4.0...v0.4.1) - 2025-11-07

### Added

- request filtering in outlet

## [0.4.0](https://github.com/doublewordai/outlet/compare/v0.3.0...v0.4.0) - 2025-09-25

### Fixed

- install rustfmt and clippy components in CI workflow
- account for time-to-first-byte vs. stream ending

## [0.3.0](https://github.com/doublewordai/outlet/compare/v0.2.0...v0.3.0) - 2025-09-02

### Added

- pass full RequestData to handle_response and enhance correlation ID generation

## [0.2.0](https://github.com/doublewordai/outlet/compare/v0.1.0...v0.2.0) - 2025-08-27

### Added

- (breaking) store headers as bytes so that axum::HeaderMap isnt in the external interface
- (breaking) make trait async

## [0.1.0] - 2025-08-27

### Added
- Initial release of outlet crate
- HTTP request/response logging middleware for Axum
- Request body capture and streaming support
- Configurable size limits and capture settings
- Correlation ID tracking
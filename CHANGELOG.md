# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.7](https://github.com/abemedia/cargo-npm/compare/v0.1.6...v0.1.7) - 2026-12-10

### Other

- set cargo resolver version ([#61](https://github.com/abemedia/cargo-npm/pull/61))

## [0.1.6](https://github.com/abemedia/cargo-npm/compare/v0.1.5...v0.1.6) - 2026-12-10

### Other

- declare MSRV 1.91 and check it in CI ([#57](https://github.com/abemedia/cargo-npm/pull/57))

## [0.1.5](https://github.com/abemedia/cargo-npm/compare/v0.1.4...v0.1.5) - 2026-11-11

### Added

- ignore whitespace inside template placeholders ([#39](https://github.com/abemedia/cargo-npm/pull/39))

### Other

- *(deps)* bump tokio from 1.53.3 to 1.54.1 ([#49](https://github.com/abemedia/cargo-npm/pull/49))
- *(deps)* bump toml from 1.1.8+spec-1.1.0 to 1.2.1+spec-1.1.0 ([#50](https://github.com/abemedia/cargo-npm/pull/50))
- *(deps)* bump flate2 from 1.1.10 to 1.1.11 ([#51](https://github.com/abemedia/cargo-npm/pull/51))
- *(deps)* bump tokio from 1.53.1 to 1.53.3 ([#46](https://github.com/abemedia/cargo-npm/pull/46))
- *(deps)* bump serde_json from 1.0.151 to 1.0.154 ([#47](https://github.com/abemedia/cargo-npm/pull/47))
- *(deps)* bump toml from 1.1.6+spec-1.1.0 to 1.1.8+spec-1.1.0 ([#48](https://github.com/abemedia/cargo-npm/pull/48))
- *(deps)* bump clap from 4.6.6 to 4.6.7 ([#45](https://github.com/abemedia/cargo-npm/pull/45))
- *(deps)* bump toml from 1.1.4+spec-1.1.0 to 1.1.6+spec-1.1.0 ([#44](https://github.com/abemedia/cargo-npm/pull/44))
- *(deps)* bump flate2 from 1.1.9 to 1.1.10 ([#41](https://github.com/abemedia/cargo-npm/pull/41))
- *(deps)* bump clap from 4.6.5 to 4.6.6 ([#42](https://github.com/abemedia/cargo-npm/pull/42))

## [0.1.4](https://github.com/abemedia/cargo-npm/compare/v0.1.3...v0.1.4) - 2026-08-01

Re-release of 0.1.3 with no code changes, cutting a single consistent version across
crates.io, GitHub and npm after the initial npm release pipeline failed partway through.
0.1.3 has been retracted (yanked on crates.io, deleted on npm) - use 0.1.4 instead.

cargo-npm is now available on npm (`npm install -g cargo-npm`, or `npx cargo-npm`) and as
prebuilt binaries via `cargo binstall cargo-npm`.

## [0.1.3](https://github.com/abemedia/cargo-npm/compare/v0.1.2...v0.1.3) - 2026-08-01

### Other

- add release pipeline uploading binaries and publishing to npm ([#31](https://github.com/abemedia/cargo-npm/pull/31))
- *(deps)* relax glob requirement to 0.3 and refresh lockfile ([#34](https://github.com/abemedia/cargo-npm/pull/34))
- exclude .github directory excluded from package ([#33](https://github.com/abemedia/cargo-npm/pull/33))
- *(deps)* bump serde from 1.0.228 to 1.0.229 ([#23](https://github.com/abemedia/cargo-npm/pull/23))
- *(deps)* bump tokio from 1.52.3 to 1.53.1 ([#22](https://github.com/abemedia/cargo-npm/pull/22))
- *(deps)* bump glob from 0.3.3 to 0.3.4 ([#24](https://github.com/abemedia/cargo-npm/pull/24))
- *(deps)* bump clap from 4.6.1 to 4.6.4 ([#21](https://github.com/abemedia/cargo-npm/pull/21))
- *(deps)* bump anyhow from 1.0.103 to 1.0.104 ([#25](https://github.com/abemedia/cargo-npm/pull/25))
- *(deps)* bump serde_json from 1.0.150 to 1.0.151 ([#27](https://github.com/abemedia/cargo-npm/pull/27))
- *(deps)* bump toml from 1.1.2+spec-1.1.0 to 1.1.4+spec-1.1.0 ([#26](https://github.com/abemedia/cargo-npm/pull/26))
- *(deps)* bump actions/setup-node from 6 to 7 ([#20](https://github.com/abemedia/cargo-npm/pull/20))
- fix clippy useless_borrows_in_formatting warning ([#28](https://github.com/abemedia/cargo-npm/pull/28))
- *(deps)* bump actions/checkout from 6 to 7 ([#17](https://github.com/abemedia/cargo-npm/pull/17))
- *(deps)* bump anyhow from 1.0.102 to 1.0.103 ([#18](https://github.com/abemedia/cargo-npm/pull/18))
- *(deps)* bump serde_json from 1.0.149 to 1.0.150 ([#15](https://github.com/abemedia/cargo-npm/pull/15))
- *(deps)* bump tokio from 1.52.1 to 1.52.3 ([#16](https://github.com/abemedia/cargo-npm/pull/16))
- *(deps)* bump tar from 0.4.45 to 0.4.46 ([#14](https://github.com/abemedia/cargo-npm/pull/14))

## [0.1.2](https://github.com/abemedia/cargo-npm/compare/v0.1.1...v0.1.2) - 2026-05-01

### Other

- update Cargo.lock dependencies

## [0.1.1](https://github.com/abemedia/cargo-npm/compare/v0.1.0...v0.1.1) - 2026-04-19

### Added

- *(shim)* detect musl without spawning ldd ([#8](https://github.com/abemedia/cargo-npm/pull/8))

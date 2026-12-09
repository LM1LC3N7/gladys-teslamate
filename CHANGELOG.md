# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Trademark notice for Tesla (no logo: the Tesla site is not readable, so no official logo could be taken)

## [0.1.2] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-10

### Added

- Teslas read from TeslaMate over the local MQTT broker of the user (read
  only): battery levels, rated and estimated range, charging state, power,
  current and voltage, energy added, charge limit, plugged in, inside and
  outside temperatures, climate, odometer (never decreasing), locks, Sentry
  mode, doors, trunks, windows, tyre pressures and the state of each car.
- The TeslaMate geofence (on by default) and the position rounded to about
  100 m (off by default); turning either off erases the value shown.
- `MQTT_NAMESPACE` support; at most 20 cars; one car under two ids flagged
  (salted VIN fingerprint in memory, the VIN never shown nor kept).
- Values kept by the broker never sent as new: dated, or not sent.
- Refused credentials: a stop persisted in `/data`, next tries 15 min, 1 h,
  6 h, then every 24 h; messages bounded before they are read (MQTT 5
  `maximumPacketSize` and a guard on the socket); MQTT 3.1.1 fallback.
- "Test the connection" button naming the cars TeslaMate publishes.
- User guides in English and French.
- An option turned off erases its value even when it was turned off while
  the integration was stopped; turned on, the values kept by the broker are
  read again.
- Deleting the odometer feature (or the car) and adding it back lets the
  odometer start over after an absurd value, without a restart.
- /data slow or unreadable at start is never taken for "no stop".
- The connection is tried every minute after three failures in a row; the
  states wait longer while Gladys fails, with one warning a minute.

[Unreleased]: https://github.com/LM1LC3N7/gladys-teslamate/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-teslamate/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-teslamate/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-teslamate/releases/tag/v0.1.1

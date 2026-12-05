# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [1.0.2] - 2026-12-05

### Changed

- Docs: Gladys zones are not read by the integration (the SDK cannot); create them as OwnTracks regions.

## [1.0.1] - 2026-10-22

### Security

- Rebuilt on Node.js 24.22.1, the October 2026 security release (remote code
  execution in the Brotli decoder, CVE-2026-111497; TLS hostname and DNS
  fixes).

## [1.0.0] - 2026-10-20

### Added

- One Gladys device per phone of the OwnTracks Recorder: at home, presence
  signal, distance from home, battery, time of the last position, OwnTracks
  region.
- Live updates through the Recorder's WebSocket, with a fallback on its HTTP
  API while it is down; optional Basic auth for a Recorder behind a reverse
  proxy.
- Presence: "At home" by a radius around the Gladys house or by an OwnTracks
  region, and a "Presence" signal for the "Check user presence" scene action.
- Scene triggers: phone arrives home, leaves home, enters or leaves an
  OwnTracks region, no position received for 1 to 48 hours.
- Scene action "Get the position of a phone": a ready sentence, the region,
  the distance from home, the battery.
- Dashboard widget "Phones and presence".
- Coordinates kept in the container unless "Share coordinates" is enabled (map
  links); never in the logs.
- Texts and documentation in English, French, German and Spanish.

[Unreleased]: https://github.com/guim31/gladys-owntracks/compare/v1.0.2...HEAD
[1.0.2]: https://github.com/guim31/gladys-owntracks/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/guim31/gladys-owntracks/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/guim31/gladys-owntracks/releases/tag/v1.0.0

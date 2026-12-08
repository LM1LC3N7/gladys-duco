# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.5] - 2026-12-08

### Changed

- Cover: the official logo of Duco (with its trademark notice)

## [0.1.4] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.3] - 2026-11-24

### Changed

- Integration SDK 0.16.1 (no change for the devices).

## [0.1.2] - 2026-10-23

## [0.1.1] - 2026-10-18

### Added

- Duco ventilation read over the local API of the Connectivity Board (no
  cloud, no account), by its IP address: one device per node (box, valves,
  room controls, sensors), keyed by the board serial and the node number.
- Ventilation state and mode (read), flow (%), time remaining, CO2,
  humidity and temperature when the node has them; outdoor, supply, extract
  and exhaust air temperatures and the days before the filter change on
  heat recovery boxes. Node names from the Duco app.
- The ventilation mode as a list (automatic, manual 1/2/3, permanent 1/2/3,
  away…) on the box and the valves, refused unless "Allow the commands" is
  on (off by default). Each command reads the node again and is sent in the
  same turn of the request queue (no other request in between), with the
  option checked right before the sending; one still waiting behind a slow
  read at its deadline leaves the queue and is refused unsent, about 3.5 s
  after the click, so Gladys always gets the answer within its 5 s.
- The list keeps every state it offered once (in a fixed order); a state the
  node no longer advertises is refused unsent.
- Reads every 30 s (configurable); failures retried after 30 s to 5
  minutes; a 429 pauses every path, kept in `/data`, and the state of the
  nodes shows "Paused (HTTP 429)"; a secondary read failing never blocks the
  nodes.
- Box air temperatures and filter: read with a 5 s limit; on failure tried
  again 5 minutes later, then every hour, logged only when their state
  changes; after three error answers in a row (4xx or unreadable), not read
  again until a restart.
- Documentation: the flow may show as a fan in HomeKit but refuses every
  command; Away and Permanent last until the next change, there is no "off";
  picking the running timed state again does not restart its timer; the
  list keeps its value when the node's state is not one of its options.
- A node no longer reported by the box keeps its device, marked unreachable;
  the status names it. A republished device never loses a feature.
- "Test the connection" button; documentation in English and French;
  `LICENSE` and `THIRD_PARTY_NOTICES.md` shipped in the image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-duco/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/LM1LC3N7/gladys-duco/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-duco/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-duco/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-duco/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-duco/releases/tag/v0.1.1

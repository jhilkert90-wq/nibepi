# Changelog

All notable changes of this fork. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Details: [docs/FORK.md](docs/FORK.md).

## [1.2.2] - 2026-12-10

### Fixed
- Automatic reset of alarm 251 is reliable: alarm 45001 is polled, the reset is sent with
  priority and repeated (limited per hour) until the alarm is gone.
- The write queue to the pump is first-in-first-out instead of last-in-first-out.
- Home Assistant discovery: `unique_id`, device, availability, correct device and state
  classes and units; discovery is resent after reconnects and HA restarts.
- `adjust_s1`/`adjust_s2` set over MQTT no longer break after a restart.
- Retained MQTT `set` messages are no longer written to the pump on every reconnect.
- Non-numeric MQTT payloads are ignored instead of becoming `NaN`.
- Only one MQTT client at a time (commands could run twice).
- `s32` and `s8` decoding; missing-sensor values are not published.
- An unsupported pump model no longer crashes NibePi.

### Added
- Writable registers as Home Assistant `number`/`switch`/`select` entities
  (`mqtt.discovery_writable`: `true` for all, or a list), read in the background
  (`mqtt.discovery_writable_interval_s`).
- Options `system.alarm_reset`, `system.telemetry`, `mqtt.set_allowlist`.
- MQTT topics `<topic>status` and `<topic>alarm_reset`.
- Unit tests (`npm test`).

### Changed
- The cloud ping to Anerdins is opt-in (`system.telemetry`), default off.
- The value topic `<topic><register>` is retained.
- New discovery topic `homeassistant/sensor/nibepi_<id>/<register>/config`; the old one is cleared.

# Progress

## Landed
- 2026-12-10, 1.2.2: alarm-251 reset with polling, priority, retries and hourly limit;
  FIFO write queue; HA discovery (unique_id, device, availability, classes, state classes,
  resend); MQTT fixes (retained commands, non-numeric payloads, adjust_s1/s2 Buffer, single
  client); s32/s8 decoding and missing-sensor values; cloud ping opt-in; safe model require;
  unit tests for `lib/ha.js`.

## Not tested on hardware
- Nothing in 1.2.2 has run against a real pump yet (no hardware in the coding session).

## Known gaps
- Writable registers are HA sensors only.
- `docker/nibepi/index.js` is an old copy and has none of the fixes.
- S-series reads one register, so 32-bit values are wrong there.

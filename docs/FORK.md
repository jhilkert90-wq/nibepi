# Changes in this fork (branch 1.2.2)

This fork starts from upstream `anerdins/nibepi` branch `1.2.1` (upstream is no longer maintained).
Everything below is opt-out or backward compatible unless noted.

## Automatic alarm reset
NibePi resets alarm 251 ("Komm.f. MODBUS", e.g. EB100-EP14) by writing `45171 = 1`.

- The alarm register 45001 is read every `poll_s` seconds and on every product-info message
  (0x6D) from the pump. Upstream only checked on the 0x6D message.
- A reset is sent with priority: it goes to the front of the write queue.
- After a reset the alarm is read again after 30 s; while it is still active the reset is
  repeated every `retry_s` seconds, at most `max_per_hour` times per hour. The limit keeps a
  real fault (NIBE: "contact your installer if the alarm repeats") from being hidden forever.
- Every attempt is logged (kind `Alarm`) and published retained on `<topic>alarm_reset` as JSON
  `{alarm, action, attempts_last_hour, timestamp}`; `action` is `reset`, `too_soon`, `limit`,
  `not_in_list` or `no_alarm`.

```json
"system": {
    "alarm_reset": { "enable": true, "ids": [251], "poll_s": 60, "retry_s": 120, "max_per_hour": 10 }
}
```

## Write queue
The write queue to the pump was last-in-first-out, so a queued write (such as the alarm reset)
could wait behind newer writes for a long time. It is now first-in-first-out, priority writes go
first and an identical write that is already waiting is not queued twice
(`backend.js`, `nibegw-client.js`). `setData` now retries three times (5 s apart) when the core
is not connected, and reports an error instead of dropping the value silently.

## Home Assistant MQTT discovery
Discovery payloads now carry:

- `unique_id` (`nibepi_<id>_<register>`) and a `device` (NIBE <model>, firmware), so the
  entities can be edited in HA and are grouped under one device;
- `default_entity_id` `sensor.nibe_<title>`, which keeps the entity ids of older versions;
- availability: `<topic>status` is `online`/`offline` (retained, last will);
- correct device classes and units (current for A, power for W/kW, voltage, frequency,
  pressure, humidity, volume flow, duration) and `state_class` (`measurement`;
  `total_increasing` for 32-bit kWh and operating-time counters, so they work in the energy
  dashboard). Unknown NIBE units are mapped (`ºC` → `°C`, `secs` → `s`, `hrs` → `h`,
  `days` → `d`, `l/m` → `L/min`); `""`, `" "` and `"1"` mean no unit. Registers with a value
  map get no unit fields because they publish text.

The discovery topic is now `homeassistant/sensor/nibepi_<id>/<register>/config`; the old
topic `homeassistant/sensor/<register>/config` is cleared, so the old entity is removed once.
Discovery is sent again after every MQTT reconnect and when HA announces `online` on
`homeassistant/status`. The plain value topic `<topic><register>` is now retained.

`<id>` is `config.system.id` or, if empty, derived from the MAC address (same value the old
cloud ping used).

## MQTT robustness and safety
- Commands (`.../set`, `.../add`, `.../remove`) from **retained** messages are ignored; before,
  a retained `set` was written to the pump again on every reconnect.
- Optional allowlist for writes: `"mqtt": {"set_allowlist": ["47011", "47398"]}`. Empty means
  every writable register (as before).
- Non-numeric payloads (`unavailable`, text) are ignored instead of becoming `NaN`, both for
  `set` and for MQTT temperature sensors.
- `adjust_s1` / `adjust_s2` are stored as numbers. Before, the raw MQTT buffer was stored and
  became `{"type":"Buffer",...}` in `config.json` after a restart, which broke the curve
  adjustment (`NaN`). Such stored values are repaired on load.
- Only one MQTT client at a time; a reconnecting client is left alone (before, a second client
  could be created and every command ran twice).

## Decoding
- `s32`: correct two's complement (upstream subtracted 4294967294, off by two; on the serial
  path this only affected the value 2147483647, because the bytes are already combined into a
  signed 32-bit number).
- `s8`: raw 128 is −128.
- Missing-sensor values (`s16` −32768, `s32` −2147483648) are not published.

## Privacy and smaller fixes
- The ping to Anerdins cloud (model, firmware, version, id; plain HTTP every 30 min) is now
  opt-in: `"system": {"telemetry": true}`. Default off.
- Model names from the bus or config are checked before `require()`; an unsupported model no
  longer crashes NibePi at the first announcement.
- Loop variables in the model loading are no longer implicit globals.

## Not changed
- Writable registers are still published as HA `sensor`, not `number`/`select`.
- The built-in MQTT broker, the Modbus TCP server on `0.0.0.0:8502` and `mqtt://` without TLS.
- `docker/nibepi/index.js` (an older copy) and the S-series decoding of 32-bit registers
  (only one register is read).

## Tests
`npm test` (`node --test test/*.test.js`) covers the helpers in `lib/ha.js`.

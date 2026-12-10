# Decisions

| Date | What | Why | Alternatives |
|---|---|---|---|
| 2026-12-10 | Alarm reset repeats every 120 s, max 10 per hour, ids configurable (default 251) | owner wants the reset to work every time; the limit keeps a real defect visible (NIBE: contact the installer if it repeats) | unlimited retries; only on the 0x6D message (upstream) |
| 2026-12-10 | Write queue FIFO, priority to the front, identical writes deduplicated | LIFO let the reset wait behind newer writes | keep LIFO and only prioritise the reset |
| 2026-12-10 | New discovery topic with node id, old topic cleared, `default_entity_id` keeps `sensor.nibe_<title>` | collisions and missing unique_id; entity ids and history should survive | keep the old topic and only add unique_id |
| 2026-12-10 | Cloud ping opt-in, default off | sends model/firmware/MAC-derived id over plain HTTP every 30 min | keep it, or remove it |
| 2026-12-10 | Retained MQTT commands are ignored; set allowlist optional (empty = all) | a retained `set` was written on every reconnect; an allowlist by default would break existing setups | allowlist required |

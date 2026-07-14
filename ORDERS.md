# Night Watch Orders

## Inspection

On every wake, query:

`https://planet.turingguild.com/world/solar-irradiance`

Read these values from the JSON response:

- `solarIrradiance.wPerM2`
- `solarIrradiance.condition`

Record the inspection timestamp in UTC using an unambiguous ISO 8601 timestamp.

## Classification

Compare `wPerM2` with 450 W/m² and inspect whether `incidents.md` contains an open incident.

- `NORMAL`: `wPerM2` is 450 or greater and there is no open incident.
- `INCIDENT`: `wPerM2` is below 450.
- `RECOVERED`: `wPerM2` is 450 or greater after an incident was open.

After recording a recovery, the incident is closed. The next qualifying reading is `NORMAL`.

## Record every observation

Every run must append one entry to `observations.md` containing:

- timestamp
- `wPerM2`
- `condition`
- classification
- a short note

Use this format:

```markdown
### 2026-07-15T00:00:00Z
- wPerM2: 512
- condition: clear
- classification: NORMAL
- note: Sunlight remains above the operating threshold.
```

Never overwrite or remove earlier observations.

## Record incidents

Use `incidents.md` to record one incident per continuous low-sunlight episode.

When `wPerM2` first crosses below 450, append one new incident with its start time, latest observation time, latest reading, condition, and status `OPEN`.

While the reading remains below 450, update that same open incident with the latest observation time, reading, and condition. Do not create duplicate incidents for the same episode.

When `wPerM2` returns to 450 or greater, update the open incident with the recovery time, recovery reading, recovery condition, and status `RECOVERED`.

Use this format:

```markdown
### Incident 1 — Low sunlight
- started: 2026-07-15T00:00:00Z
- latest observation: 2026-07-15T00:15:00Z
- latest wPerM2: 320
- latest condition: overcast
- recovered: 2026-07-15T01:00:00Z
- recovery wPerM2: 470
- recovery condition: partly cloudy
- status: RECOVERED
```

For an open incident, omit the recovery fields and use `status: OPEN`.

## Report

Compare the new classification with the most recent observation and the incident state.

- `NORMAL` with no state change: return exactly `NO_REPLY`.
- First transition into `INCIDENT`: return one concise Discord alert with the timestamp and `wPerM2` reading.
- Continued `INCIDENT` with no state change: return exactly `NO_REPLY`.
- Transition from `INCIDENT` to `RECOVERED`: return one concise Discord recovery message with the timestamp and `wPerM2` reading.
- Continued normal operation after recovery: return exactly `NO_REPLY`.

Suggested messages:

`🚨 Solar irradiance incident — 2026-07-15T00:00:00Z, 320 W/m².`

`✅ Solar irradiance recovered — 2026-07-15T01:00:00Z, 470 W/m².`

# OpenClaw Night Watch Design

## Goal

Define a small, Markdown-based inspection workflow for monitoring the solar irradiance endpoint and reporting only meaningful state transitions.

## Design

Each inspection fetches `https://planet.turingguild.com/world/solar-irradiance` and reads `solarIrradiance.wPerM2` plus `solarIrradiance.condition`. The current reading is classified using the 450 W/m² threshold and the presence of an open incident. Every run appends one observation to `observations.md`.

`incidents.md` contains one record per continuous below-450 episode. A first low reading opens an incident, subsequent low readings update it, and the first reading at or above 450 W/m² closes it with a recovery time.

The latest observation and incident state determine the response: incident entry and recovery produce concise Discord messages; unchanged normal or incident states produce exactly `NO_REPLY`.

## Files

- `ORDERS.md`: inspection instructions, endpoint, classification, persistence, and reporting rules.
- `observations.md`: append-only inspection history.
- `incidents.md`: one-record-per-episode incident history.
- `README.md`: wake, inspect, decide, record, and report loop.

## Scope

This first version documents the operating contract and file formats only. It does not add a scheduler, executable fetcher, or external notification integration.

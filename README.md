# OpenClaw Night Watch

OpenClaw Night Watch is a small inspection loop for solar irradiance at the Turing Guild world endpoint.

## The loop

1. **Wake** — Start one inspection run.
2. **Inspect** — Query `https://planet.turingguild.com/world/solar-irradiance` and read `solarIrradiance.wPerM2` and `solarIrradiance.condition`.
3. **Decide** — Classify the reading as `NORMAL`, `INCIDENT`, or `RECOVERED` using the 450 W/m² threshold and the current incident state.
4. **Record** — Append the timestamp, reading, condition, classification, and a short note to `observations.md`. Create, update, or recover the single matching episode in `incidents.md`.
5. **Report** — Alert Discord only when entering an incident or recovering. Return exactly `NO_REPLY` when the state has not changed.

## State rules

An incident starts when irradiance first falls below 450 W/m². All subsequent low readings belong to that same incident. When irradiance reaches 450 W/m² or higher, record the recovery time and close the incident. A later above-threshold run is normal operation.

See [ORDERS.md](ORDERS.md) for the complete inspection and reporting contract.

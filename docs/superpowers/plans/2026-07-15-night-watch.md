# OpenClaw Night Watch Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a documentation-only OpenClaw Night Watch workflow for solar irradiance inspections.

**Architecture:** `ORDERS.md` is the operational contract. `observations.md` stores every run, while `incidents.md` stores deduplicated low-sunlight episodes. `README.md` explains the complete wake-to-report loop.

**Tech Stack:** Markdown files; JSON endpoint contract.

## Global Constraints

- Query `https://planet.turingguild.com/world/solar-irradiance` on every inspection.
- Read `solarIrradiance.wPerM2` and `solarIrradiance.condition`.
- Use 450 W/m² as the classification threshold.
- Append timestamp, reading, condition, classification, and short note to every observation.
- Keep one incident per continuous low-sunlight episode.
- Return exactly `NO_REPLY` when there is no state change.

### Task 1: Create the Night Watch Markdown artifacts

**Files:**
- Create: `ORDERS.md`
- Create: `observations.md`
- Create: `incidents.md`
- Create: `README.md`

**Interfaces:**
- `ORDERS.md` defines the procedure and record formats consumed by future inspections.
- `observations.md` and `incidents.md` are the persistent Markdown state.
- `README.md` is the operator-facing overview.

- [ ] **Step 1: Write the inspection contract**

  Document the endpoint, JSON fields, classifications, incident lifecycle, append requirements, and exact reporting behavior in `ORDERS.md`.

- [ ] **Step 2: Initialize the two state files**

  Add simple headings and explicit empty-state guidance to `observations.md` and `incidents.md`.

- [ ] **Step 3: Explain the operating loop**

  Describe wake, inspect, decide, record, and report in `README.md`.

- [ ] **Step 4: Verify the artifacts**

  Run `rg -n "solar-irradiance|wPerM2|condition|NORMAL|INCIDENT|RECOVERED|NO_REPLY|observations|incidents" ORDERS.md README.md observations.md incidents.md`.

  Expected: the endpoint, both JSON fields, all classifications, `NO_REPLY`, and both state files are present; the logs contain only their headings and empty-state guidance.

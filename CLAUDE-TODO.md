# CLAUDE-TODO

Work that's planned, waiting on something, or decided against, with what's needed to pick it up again. Read
this at the start of a session (CLAUDE.md points here); update it when an item moves, and delete items once
they're released. Newest decisions win: date each status line.

## Waiting

### BYD entity IDs on the Store site
**Status (2026-11-20):** BYD Battery Box doesn't set `has_entity_name`, so per-tower entities likely default to
`sensor.bms_1_state_of_charge` (in the Store's `default_entity_ids`), and the existing BMU defaults
(`sensor.battery_management_unit_…`) may be wrong. Display only (matching is by unique ID). Needs a BYD user's
real entity IDs.

## Later (not started)
- **One total cost for battery and solar** (2026-12-12, parked by the maintainer): an ROI option for a battery and
  solar installed together on one invoice. Battery groups' costs drive Financials (cost per kWh, battery value,
  export cost), so the two ways considered were: (a) "One total for battery and solar" in Configure → ROI, used as
  the investment, with the battery groups keeping their own cost and the rest counted as solar (small change); or
  (b) battery cost optional, with Financials hidden when it's blank (bigger change). No choice made yet. The start
  date already defaults to the first battery group's install date, so installing both together needs no date option.
- **SoH trend:** fill `soh_trend` / `soh_trend_years` (the export cost basis and attribute exist, unfilled):
  years until the warranty floor from the SoH history (reported or measured).
- **Export Cost tile** on the card: revisit after the maintainer has used it for a while.
- **Store: wanted sensor profiles** (Store README list): Growatt, Sofar, SolaX, Victron, GivEnergy, Fox ESS, Solis,
  SolarEdge, Tesla Powerwall, Enphase IQ, EcoFlow. Check each integration's source for unique IDs, SoH, SoC and
  per-tower counters before adding (CLAUDE.md rules).
- **Mini card** (2026-11-21): a compact card for the Energy Manager dashboard. What it shows, its size and how it
  fits Energy Manager's layout are to settle with the maintainer. Likely the same element with a `mode` option (or
  a second element in the same file) reading the same `battery_ledger/card/setups` data, so the figures and
  settings stay in one place.
- **Mobile phone version** (2026-11-21): a layout for phone widths (~360–430 px). The 2-column tiles, the Paid
  back row and the Cost per kWh dropdown haven't been checked that narrow yet. Either the main card adapts to its
  width, or it's a mode of the mini card: to settle.

## Decided against (and why)
- **Energy Pilot's control mappings, integration-name list and chemistry regex in the Store** (2026-11-20): only
  its capacity method and wanted-profiles idea were taken.
- **Per-tower energy from integrated power** for SoC-only towers (GoodWe battery 2, Deye P3 / ESPHome battery 2)
  (2026-11-20): at BatteryLedger's update interval it's noticeably less accurate; those are measured as one battery.
- **"Estimated Cycles Life"** (2026-11): dropped by the maintainer.
- **A custom label for skipping releases** (2026-11-20): repo uses GitHub's default labels only; `[skip release]`
  in the PR title or description instead.

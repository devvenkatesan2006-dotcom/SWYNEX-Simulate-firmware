# SWYNEX-Simulate-firmware
## Input & Schema Notes 

- **Brief vs. supplied sample:** `task-brief (1).pdf` references `practice-data.csv`, whereas the downloaded input file in this workspace is `mock-input (5).json` (`SAMPLE-0001` through `SAMPLE-0024`).
- **Dataset summary:** 24 hourly records spanning `2026-01-01T08:00:00Z` to `2026-01-02T07:00:00Z`.
  - **Sensors:** `temperature` (9), `voltage` (8), `current` (7).
  - **Statuses:** `pending` (11), `closed` (7), `open` (6).
  - **Threshold checks:** 13 of 24 records have `value >= threshold`.
- **Reproducibility handling:** The simulator ingests `mock-input (5).json` directly as the source of truth. If a CSV copy is generated for downstream tooling, it is derived strictly from the JSON records and should not be treated as a separate raw dataset.

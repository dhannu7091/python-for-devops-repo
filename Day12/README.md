# Day 12: CSV Reports

## Learning Goals

- Read CSV files using Python's `csv` module.
- Transform tabular operational data.
- Generate a clean CSV report.

## Tasks

1. Create `server_metrics.py`.
2. Read `server_metrics.csv` with `server`, `cpu`, `memory`, and `disk` columns.
3. Validate numeric values and skip invalid rows with a warning.
4. Calculate average CPU, memory, and disk usage.
5. Create `server_metrics_report.csv` with server status and usage values.
6. Display a short summary in the terminal.

## Acceptance Criteria

- Valid rows are processed correctly.
- Invalid rows produce a readable warning.
- The report contains one output row for every valid input row.

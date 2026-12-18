# Day 11: JSON Data Processing

## Learning Goals

- Read and write JSON files with Python.
- Validate JSON structure and required fields.
- Convert JSON data into a useful report.

## Tasks

1. Create `server_inventory.py`.
2. Read `servers.json` containing a list of server objects.
3. Validate that each server has `name`, `cpu`, and `memory`.
4. Print a summary showing total servers and count by health status.
5. Write the summary to `server_summary.json`.
6. Handle invalid JSON and missing fields with clear error messages.

## Acceptance Criteria

- Script runs with `python3 server_inventory.py`.
- Invalid input does not crash with an unhandled traceback.
- Output JSON is valid and contains totals and status counts.

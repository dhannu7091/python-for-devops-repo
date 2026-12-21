# Day 16: Regular Expressions

## Learning Goals

- Extract structured data with regular expressions.
- Use named groups and compiled patterns.
- Parse real-world log formats.

## Tasks

1. Create `log_parser.py`.
2. Parse lines containing timestamp, level, service, and message.
3. Use named capture groups for each field.
4. Count messages by log level and service.
5. Extract IP addresses and HTTP status codes.
6. Write a parsed report to `parsed_log_report.json`.

## Acceptance Criteria

- Valid lines are parsed consistently.
- Malformed lines are counted as invalid instead of crashing.
- JSON report includes level counts, service counts, and invalid-line count.

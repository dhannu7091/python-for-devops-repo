# Day 18: REST API Basics

## Learning Goals

- Make HTTP requests with `requests`.
- Parse JSON responses.
- Handle HTTP and network errors.

## Tasks

1. Create `api_status_checker.py`.
2. Accept one or more API URLs from a CLI argument.
3. Send GET requests with a timeout.
4. Record status code, response time, and JSON availability.
5. Retry transient failures a limited number of times.
6. Print a summary and write `api_status_report.json`.

## Acceptance Criteria

- Every request uses an explicit timeout.
- Network and HTTP errors are handled without unhandled exceptions.
- Retry behavior is visible in the report.

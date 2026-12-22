# Day 17: Logging and Debugging

## Learning Goals

- Configure Python's `logging` module.
- Separate console and file logs.
- Add useful diagnostic context.

## Tasks

1. Create `health_check.py`.
2. Configure INFO logs for the console and DEBUG logs for a file.
3. Log server checks, warnings, and failures with timestamps.
4. Add a `--debug` option to enable DEBUG console output.
5. Ensure sensitive values are never logged.
6. Create `health_check.log` during execution.

## Acceptance Criteria

- Log messages have consistent timestamps and levels.
- Debug mode changes console verbosity.
- Errors are logged with enough context to diagnose the issue.

# Day 14: Running System Commands

## Learning Goals

- Execute system commands safely with `subprocess`.
- Capture stdout, stderr, and exit codes.
- Build a reusable command runner.

## Tasks

1. Create `command_runner.py`.
2. Implement a function that accepts a command list and timeout.
3. Capture stdout and stderr without using a shell.
4. Return a structured result containing exit code, stdout, and stderr.
5. Create `system_check.py` to run `uname`, `df`, and `whoami`.
6. Handle command-not-found and timeout errors.

## Acceptance Criteria

- Commands are passed as lists, not shell strings.
- Failed commands do not crash the script.
- Timeout and missing-command errors are clearly reported.

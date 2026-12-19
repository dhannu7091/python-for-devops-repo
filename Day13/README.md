# Day 13: Command-Line Interfaces

## Learning Goals

- Build a CLI with `argparse`.
- Use positional and optional arguments.
- Provide help text and validate user input.

## Tasks

1. Create `log_cli.py`.
2. Accept a log file path as a positional argument.
3. Add `--level` to filter `INFO`, `WARNING`, or `ERROR`.
4. Add `--output` to save the filtered output.
5. Add `--verbose` for detailed processing information.
6. Display clear errors for a missing file or unsupported level.

## Acceptance Criteria

- `python3 log_cli.py --help` displays useful usage information.
- Filtering works for each supported log level.
- Output is written to the requested file when `--output` is provided.

# Day 13 Notes: Command-Line Interfaces

## argparse Basics

`argparse` creates help text, parses options, and validates choices.

```python
import argparse

parser = argparse.ArgumentParser(description="Filter server logs")
parser.add_argument("log_file", help="path to the log file")
parser.add_argument("--level", choices=["INFO", "WARNING", "ERROR"],
                    default="ERROR")
parser.add_argument("--output", help="write filtered lines to this file")
parser.add_argument("--verbose", action="store_true")
args = parser.parse_args()
```

## Filter Lines

```python
def filter_lines(lines, level):
    prefix = level + ":"
    return [line for line in lines if line.upper().startswith(prefix)]
```

## Error Handling

```python
from pathlib import Path

path = Path(args.log_file)
if not path.is_file():
    parser.error(f"file not found: {path}")
```

## Practice Steps

1. Create `log_cli.py` using the example parser.
2. Add `--level` with choices and a default.
3. Read the input file and filter matching lines.
4. Print filtered lines to the terminal.
5. Write them to `--output` when supplied.
6. Run:

```bash
python3 log_cli.py --help
python3 log_cli.py server.log --level ERROR
python3 log_cli.py server.log --level WARNING --output warning.txt
```

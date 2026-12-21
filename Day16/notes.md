# Day 16 Notes: Regular Expressions

## Compiled Patterns

Use `re.compile()` and named groups for readable parsing.

```python
import re

pattern = re.compile(
    r"^(?P<timestamp>\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}) "
    r"(?P<level>INFO|WARNING|ERROR) "
    r"(?P<service>\w+) "
    r"(?P<message>.+)$"
)

match = pattern.match("2026-12-18T10:30:00 ERROR api Database failed")
if match:
    print(match.groupdict())
```

## Extract IP and Status

```python
ip_pattern = re.compile(r"\b(?:\d{1,3}\.){3}\d{1,3}\b")
status_pattern = re.compile(r"\bstatus=(?P<status>\d{3})\b")

text = "request from 10.0.0.5 status=503"
print(ip_pattern.findall(text))
print(status_pattern.search(text).group("status"))
```

## Counting

```python
from collections import Counter

level_counts = Counter()
service_counts = Counter()
level_counts["ERROR"] += 1
service_counts["api"] += 1
```

## Practice Steps

1. Create `log_parser.py` with the compiled pattern.
2. Parse a log file line by line.
3. Count valid lines, invalid lines, levels, and services.
4. Extract IP addresses and HTTP status codes.
5. Write `parsed_log_report.json` with `json.dump`.
6. Test malformed lines to ensure they are counted instead of crashing.

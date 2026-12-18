# Day 11 Notes: JSON Data Processing

## JSON Basics

JSON is a text format for structured data. Python's `json` module converts JSON text to Python objects and back.

```python
import json

with open("servers.json", encoding="utf-8") as file:
    servers = json.load(file)

for server in servers:
    print(server["name"], server["cpu"], server["memory"])

with open("server_summary.json", "w", encoding="utf-8") as file:
    json.dump({"total": len(servers)}, file, indent=2)
```

## Validate Input

Always validate the top-level type and required fields before using them.

```python
required = {"name", "cpu", "memory"}

if not isinstance(servers, list):
    raise ValueError("servers.json must contain a list")

for index, server in enumerate(servers):
    if not isinstance(server, dict):
        raise ValueError(f"Item {index} must be an object")
    missing = required - server.keys()
    if missing:
        raise ValueError(f"Item {index} missing: {', '.join(missing)}")
```

## Example Status Function

```python
def status(value):
    if value >= 90:
        return "CRITICAL"
    if value >= 75:
        return "WARNING"
    return "OK"
```

## Practice Steps

1. Create `servers.json` with at least four servers.
2. Create `server_inventory.py`.
3. Catch `json.JSONDecodeError`, `OSError`, and `ValueError`.
4. Calculate `OK`, `WARNING`, and `CRITICAL` counts.
5. Write the result using `json.dump(..., indent=2)`.
6. Test with missing fields and malformed JSON.

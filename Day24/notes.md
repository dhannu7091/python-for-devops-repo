# Day 24 Notes: CI/CD Integration

## Exit Codes

Use `sys.exit()` so CI can detect success or failure.

```python
import sys

def main():
    ready = check_deployment()
    print("READY" if ready else "NOT READY")
    return 0 if ready else 1

if __name__ == "__main__":
    sys.exit(main())
```

## JSON Output

```python
import json

result = {"ready": True, "checks": {"syntax": "passed"}}
print(json.dumps(result))
```

## GitHub Actions Example

```yaml
name: Python checks
on: [push, pull_request]
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.x"
      - run: python -m compileall .
      - run: pytest -v
```

## Practice Steps

1. Create `ci_check.py` with a `main()` function.
2. Return `0` on success and `1` on failure.
3. Add `--json` output.
4. Create `requirements.txt`.
5. Create `.github/workflows/python-checks.yml`.
6. Run `python3 ci_check.py`, `python3 -m compileall .`, and `pytest -v`.

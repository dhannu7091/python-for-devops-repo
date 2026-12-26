# Day 21 Notes: Unit Testing

## pytest Basics

Test function names must begin with `test_`.

```python
from health_checker import classify

def test_healthy_value():
    assert classify(74) == "OK"

def test_warning_value():
    assert classify(75) == "WARNING"

def test_critical_value():
    assert classify(90) == "CRITICAL"
```

## Parameterized Tests

```python
import pytest

@pytest.mark.parametrize(
    ("value", "expected"),
    [(74, "OK"), (75, "WARNING"), (89, "WARNING"), (90, "CRITICAL")],
)
def test_thresholds(value, expected):
    assert classify(value) == expected
```

## Fixture

```python
@pytest.fixture
def servers():
    return [
        {"name": "app-01", "cpu": 55, "memory": 62},
        {"name": "db-01", "cpu": 93, "memory": 88},
    ]
```

## Practice Steps

1. Create `test_health_checker.py`.
2. Test exact threshold boundaries.
3. Test invalid values such as negative numbers and strings.
4. Test missing `cpu` or `memory` fields.
5. Test JSON report generation using `tmp_path`.
6. Run `pytest -v` and fix every failing test.

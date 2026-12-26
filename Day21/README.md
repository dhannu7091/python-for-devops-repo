# Day 21: Unit Testing

## Learning Goals

- Write unit tests with `pytest`.
- Test success and failure paths.
- Use fixtures and parameterized tests.

## Tasks

1. Create `test_health_checker.py`.
2. Test healthy, warning, and critical threshold boundaries.
3. Test invalid usage values and missing fields.
4. Use a fixture for a sample server inventory.
5. Add a test for JSON report generation.
6. Run the suite with `pytest -v`.

## Acceptance Criteria

- Tests cover all threshold branches.
- Tests fail for incorrect status classification.
- The complete test suite passes.

# Day 24: CI/CD Integration

## Learning Goals

- Prepare Python automation for CI/CD.
- Use exit codes and machine-readable output.
- Add automated quality checks.

## Tasks

1. Create `ci_check.py` for a simple deployment readiness check.
2. Return exit code `0` for success and non-zero for failure.
3. Output results in JSON with `--json`.
4. Add `requirements.txt` for required packages.
5. Add a GitHub Actions workflow that runs tests and syntax checks.
6. Ensure CI never prints secrets or credentials.

## Acceptance Criteria

- The script works in local and CI environments.
- Failure exits with a non-zero status.
- Workflow runs tests and a Python syntax check.

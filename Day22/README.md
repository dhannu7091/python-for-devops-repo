# Day 22: Docker Automation

## Learning Goals

- Inspect Docker containers with Python.
- Parse command output safely.
- Build a reusable container health report.

## Tasks

1. Create `docker_health.py`.
2. Run `docker ps` with a JSON-compatible format.
3. Parse container name, image, status, and ports.
4. Report stopped containers and unhealthy containers.
5. Handle Docker not installed or daemon unavailable.
6. Add `--all` to include stopped containers.

## Acceptance Criteria

- Docker commands are executed without a shell.
- Missing Docker or daemon errors are clearly reported.
- The report includes container name, image, status, and health.

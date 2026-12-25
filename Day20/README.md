# Day 20: Object-Oriented Automation

## Learning Goals

- Design classes for DevOps automation.
- Use encapsulation and reusable methods.
- Separate configuration, checks, and reporting.

## Tasks

1. Create `server_monitor.py`.
2. Define a `Server` class with name, host, and thresholds.
3. Define a `HealthChecker` class for CPU, memory, and disk checks.
4. Define a `ReportGenerator` class for text and JSON output.
5. Add a `Monitor` class that coordinates checks and reports.
6. Keep classes focused and avoid duplicated logic.

## Acceptance Criteria

- Each class has one clear responsibility.
- The script accepts a JSON inventory file.
- Text and JSON reports are generated successfully.

# Day 20 Notes: Object-Oriented Automation

## Basic Class

```python
class Server:
    def __init__(self, name, host, cpu_limit=75, memory_limit=75):
        self.name = name
        self.host = host
        self.cpu_limit = cpu_limit
        self.memory_limit = memory_limit
```

## Separate Responsibilities

```python
class HealthChecker:
    def check(self, value, limit):
        if value >= limit + 15:
            return "CRITICAL"
        if value >= limit:
            return "WARNING"
        return "OK"

class ReportGenerator:
    def to_text(self, results):
        return "\n".join(
            f"{item['server']}: {item['status']}" for item in results
        )

class Monitor:
    def __init__(self, checker, reporter):
        self.checker = checker
        self.reporter = reporter

    def run(self, servers):
        return [self.checker.check(server["cpu"], 75) for server in servers]
```

## Practice Steps

1. Create `server_monitor.py`.
2. Define `Server`, `HealthChecker`, `ReportGenerator`, and `Monitor`.
3. Keep JSON loading separate from health-check logic.
4. Let `Monitor` coordinate the other classes.
5. Generate text and JSON reports.
6. Test that changing report format does not require changing `HealthChecker`.

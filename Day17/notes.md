# Day 17 Notes: Logging and Debugging

## Logger Configuration

Use `logging.getLogger()` instead of configuring the root logger repeatedly.

```python
import logging

logger = logging.getLogger("health_check")
logger.setLevel(logging.DEBUG)

console = logging.StreamHandler()
console.setLevel(logging.INFO)

file_handler = logging.FileHandler("health_check.log")
file_handler.setLevel(logging.DEBUG)

formatter = logging.Formatter(
    "%(asctime)s %(levelname)s %(name)s %(message)s"
)
console.setFormatter(formatter)
file_handler.setFormatter(formatter)

logger.addHandler(console)
logger.addHandler(file_handler)
```

## Useful Messages

```python
logger.info("Checking server %s", "app-01")
logger.warning("CPU usage is high: %s%%", 82)
logger.error("Health check failed for %s", "db-01")
logger.debug("Raw response: %s", {"status": "ok"})
```

## Avoid Secrets

Never log tokens, passwords, private keys, or complete authorization headers.

```python
logger.debug("Request sent to %s", url)
# Do not log: logger.debug("Authorization: %s", token)
```

## Practice Steps

1. Create `health_check.py`.
2. Configure console INFO and file DEBUG levels.
3. Add `--debug` to set console level to DEBUG.
4. Log healthy, warning, and failure cases.
5. Run once normally and once with `--debug`.
6. Inspect `health_check.log` and confirm no secret values appear.

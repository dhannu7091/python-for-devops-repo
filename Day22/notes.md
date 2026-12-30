# Day 22 Notes: Docker Automation

## Run Docker Safely

Pass Docker arguments as a list and capture output.

```python
import subprocess

command = [
    "docker", "ps",
    "--format", "{{json .}}",
]
result = subprocess.run(command, capture_output=True, text=True, check=False)
```

## Parse JSON Lines

Docker's `--format "{{json .}}"` emits one JSON object per line.

```python
import json

containers = []
for line in result.stdout.splitlines():
    containers.append(json.loads(line))
```

## Error Handling

```python
except FileNotFoundError:
    print("Docker is not installed")
except subprocess.TimeoutExpired:
    print("Docker command timed out")

if result.returncode != 0:
    print(f"Docker error: {result.stderr}")
```

## Practice Steps

1. Create `docker_health.py`.
2. Run `docker ps --format "{{json .}}"`.
3. Add `-a` when `--all` is supplied.
4. Parse each JSON line.
5. Report container name, image, status, and ports.
6. Test missing Docker and a stopped Docker daemon.

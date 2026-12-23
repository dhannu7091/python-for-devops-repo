# Day 18 Notes: REST API Basics

## GET Request

Always set a timeout and inspect `status_code`.

```python
import requests

response = requests.get("https://api.example.com/status", timeout=5)
print(response.status_code)
print(response.elapsed.total_seconds())

try:
    data = response.json()
except requests.exceptions.JSONDecodeError:
    data = None
```

## Error Handling

```python
try:
    response = requests.get(url, timeout=5)
    response.raise_for_status()
except requests.exceptions.Timeout:
    print("Request timed out")
except requests.exceptions.RequestException as error:
    print(f"Request failed: {error}")
```

## Retry Example

```python
for attempt in range(1, 4):
    try:
        response = requests.get(url, timeout=5)
        if response.status_code in {429, 500, 502, 503, 504}:
            continue
        break
    except requests.exceptions.RequestException:
        if attempt == 3:
            raise
```

## Practice Steps

1. Create `api_status_checker.py`.
2. Accept URLs from CLI arguments.
3. Record status code, response time, JSON availability, and attempts.
4. Retry only transient failures.
5. Write `api_status_report.json`.
6. Test one working URL and one intentionally invalid URL.

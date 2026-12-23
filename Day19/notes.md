# Day 19 Notes: API Authentication and Secrets

## Environment Variables

Use environment variables for runtime credentials.

```python
import os

api_url = os.getenv("API_URL")
api_token = os.getenv("API_TOKEN")

if not api_url or not api_token:
    raise RuntimeError("API_URL and API_TOKEN are required")
```

## Authenticated Request

```python
import requests

headers = {"Authorization": f"Bearer {api_token}"}
response = requests.get(api_url, headers=headers, timeout=5)
```

## Safe Dry Run

```python
if dry_run:
    print(f"Would send GET request to {api_url}")
    print("Authorization header: <redacted>")
else:
    response = requests.get(api_url, headers=headers, timeout=5)
```

## Status Handling

```python
if response.status_code == 401:
    print("Authentication failed")
elif response.status_code == 403:
    print("Access denied")
elif response.status_code == 429:
    print("Rate limited")
elif response.status_code >= 500:
    print("Server error")
```

## Practice Steps

1. Create `authenticated_api_client.py`.
2. Read `API_URL` and `API_TOKEN` from environment variables.
3. Validate them before creating a request.
4. Add `--dry-run`.
5. Handle 401, 403, 429, and 5xx responses.
6. Verify the token never appears in terminal output or logs.

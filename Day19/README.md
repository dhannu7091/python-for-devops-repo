# Day 19: API Authentication and Secrets

## Learning Goals

- Use environment variables for credentials.
- Send authenticated API requests.
- Avoid exposing secrets in logs or source code.

## Tasks

1. Create `authenticated_api_client.py`.
2. Read the API URL and token from environment variables.
3. Add the token to the `Authorization` header.
4. Validate required environment variables before making a request.
5. Handle 401, 403, 429, and 5xx responses.
6. Add a safe `--dry-run` mode that shows request details without the token.

## Acceptance Criteria

- No credential is hard-coded.
- The token is never printed to the terminal or logs.
- Missing configuration returns a clear error.

# Day 23: AWS Automation with Boto3

## Learning Goals

- Use Boto3 clients and sessions.
- Read AWS resource information.
- Apply safe, read-only automation.

## Tasks

1. Create `aws_inventory.py`.
2. Read region and profile from CLI arguments or environment variables.
3. List EC2 instances with ID, state, type, and tags.
4. List S3 buckets and creation dates.
5. Handle missing credentials and access-denied errors.
6. Write the inventory to `aws_inventory.json`.

## Acceptance Criteria

- The script performs read-only AWS operations.
- Credentials are not hard-coded.
- AWS errors are caught and reported with context.

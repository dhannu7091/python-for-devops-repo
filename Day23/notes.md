# Day 23 Notes: AWS Automation with Boto3

## Create a Session

Use a profile and region without hard-coding credentials.

```python
import boto3

session = boto3.Session(profile_name="devops", region_name="ap-south-1")
ec2 = session.client("ec2")
s3 = session.client("s3")
```

## Read EC2 Instances

```python
response = ec2.describe_instances()

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        print(instance["InstanceId"], instance["State"]["Name"])
```

## Read S3 Buckets

```python
response = s3.list_buckets()
for bucket in response["Buckets"]:
    print(bucket["Name"], bucket["CreationDate"])
```

## Handle AWS Errors

```python
from botocore.exceptions import BotoCoreError, ClientError, NoCredentialsError

try:
    response = ec2.describe_instances()
except NoCredentialsError:
    print("No AWS credentials found")
except ClientError as error:
    print(f"AWS API error: {error.response['Error']['Code']}")
except BotoCoreError as error:
    print(f"AWS SDK error: {error}")
```

## Practice Steps

1. Install `boto3` only if it is not already available.
2. Create `aws_inventory.py`.
3. Accept `--region` and `--profile`.
4. Collect EC2 ID, state, type, and tags.
5. Collect S3 bucket names and creation dates.
6. Write `aws_inventory.json` and verify the script is read-only.

**AWS Security Token Service (STS)** is a web service that enables you to request temporary, limited-privilege credentials for AWS Identity and Access Management (IAM) users or for users that you authenticate (federated users). STS is particularly useful when you need temporary credentials for accessing AWS resources without having long-lived credentials exposed.

Here's a breakdown of how **IAM** and **STS** work together, followed by code examples:

### Key Concepts of AWS STS:
1. **Temporary Security Credentials**:
   - STS provides temporary credentials, which consist of an access key, a secret key, and a session token. These credentials expire after a specified period.
   
2. **Use Cases**:
   - **Cross-account access**: Grant access to resources in another AWS account without needing permanent credentials.
   - **Federated access**: Allow users from an external identity provider to access AWS resources.
   - **Limited-privilege credentials**: Grant temporary access to resources with restricted permissions.
   
3. **Session Policies**:
   - You can attach policies that define permissions for the temporary session, further limiting access rights.

4. **Duration**:
   - You can specify how long the temporary credentials are valid (from a few minutes to several hours).

### Common API Operations in STS:
1. **AssumeRole**: Grants temporary credentials to an IAM role in another AWS account or within the same account.
2. **AssumeRoleWithWebIdentity**: Grants temporary credentials for federated users authenticated by a third-party identity provider (e.g., Google, Facebook).
3. **AssumeRoleWithSAML**: Grants temporary credentials for federated users using Security Assertion Markup Language (SAML).
4. **GetSessionToken**: Returns temporary credentials for IAM users or AWS account root users.
5. **GetFederationToken**: Returns temporary credentials for federated users.

---

### Example 1: **Using STS `AssumeRole` in Python (Boto3)**

This example demonstrates how to assume an IAM role using **Boto3**, the AWS SDK for Python. It assumes a role from a different AWS account and gains temporary credentials.

```python
import boto3

# Initialize STS client
sts_client = boto3.client('sts')

# Assume a role in another account
response = sts_client.assume_role(
    RoleArn="arn:aws:iam::123456789012:role/example-role",  # Replace with actual role ARN
    RoleSessionName="MySession",
    DurationSeconds=3600  # Session duration (1 hour)
)

# Extract temporary credentials
credentials = response['Credentials']
access_key = credentials['AccessKeyId']
secret_key = credentials['SecretAccessKey']
session_token = credentials['SessionToken']

# Use these credentials to access other AWS resources
# Example: Initialize S3 client with temporary credentials
s3_client = boto3.client(
    's3',
    aws_access_key_id=access_key,
    aws_secret_access_key=secret_key,
    aws_session_token=session_token
)

# List S3 buckets (in the assumed role's account)
response = s3_client.list_buckets()
print("S3 Buckets:", [bucket['Name'] for bucket in response['Buckets']])
```

### Example 2: **Using STS `AssumeRole` with AWS CLI**

You can also use AWS CLI to assume a role and get temporary credentials. Here’s how you can do it with the AWS CLI:

```bash
aws sts assume-role \
    --role-arn arn:aws:iam::123456789012:role/example-role \
    --role-session-name MySession \
    --duration-seconds 3600
```

This returns temporary credentials in the CLI output:

```json
{
    "Credentials": {
        "AccessKeyId": "ASIA...",
        "SecretAccessKey": "wJal...",
        "SessionToken": "AQoD...",
        "Expiration": "2024-10-03T16:44:03Z"
    },
    "AssumedRoleUser": {
        "AssumedRoleId": "AROA...",
        "Arn": "arn:aws:sts::123456789012:assumed-role/example-role/MySession"
    }
}
```

You can then export these credentials to your environment:

```bash
export AWS_ACCESS_KEY_ID=ASIA...
export AWS_SECRET_ACCESS_KEY=wJal...
export AWS_SESSION_TOKEN=AQoD...
```

### Example 3: **Using STS for Temporary Federated User Access (AssumeRoleWithWebIdentity)**

In this example, you’re assuming a role with web identity from a trusted external provider like Google or Facebook.

```python
import boto3

# Initialize STS client
sts_client = boto3.client('sts')

# Assume a role with Web Identity (e.g., Google, Facebook)
response = sts_client.assume_role_with_web_identity(
    RoleArn='arn:aws:iam::123456789012:role/web-identity-role',
    RoleSessionName='WebIdentitySession',
    WebIdentityToken='your-identity-provider-token',  # Token from identity provider
    DurationSeconds=3600
)

# Extract temporary credentials
credentials = response['Credentials']
access_key = credentials['AccessKeyId']
secret_key = credentials['SecretAccessKey']
session_token = credentials['SessionToken']

# Use these credentials for AWS operations
```

---

### Example 4: **Creating a Temporary Session for an IAM User with `GetSessionToken`**

If you want to create temporary credentials for an IAM user without assuming a role, you can use the `GetSessionToken` API:

```python
import boto3

# Initialize STS client
sts_client = boto3.client('sts')

# Get temporary session token for the current IAM user
response = sts_client.get_session_token(DurationSeconds=3600)

# Extract temporary credentials
credentials = response['Credentials']
access_key = credentials['AccessKeyId']
secret_key = credentials['SecretAccessKey']
session_token = credentials['SessionToken']

# Use these credentials for AWS operations
```

### Scenario: **Cross-Account Access with STS**

Imagine a scenario where one account (Account A) needs to access S3 resources in another account (Account B). Here’s how you would do it using **STS**:

1. **Account B (resource owner)** creates a role (`S3ReadOnlyRole`) with permissions to access S3 and trusts Account A.
   
   Trust Policy Example:
   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Effect": "Allow",
               "Principal": {
                   "AWS": "arn:aws:iam::111122223333:root"
               },
               "Action": "sts:AssumeRole"
           }
       ]
   }
   ```

2. **Account A (caller)** assumes the role in Account B using `AssumeRole`, gets temporary credentials, and uses them to access Account B’s S3 bucket.

```python
response = sts_client.assume_role(
    RoleArn="arn:aws:iam::123456789012:role/S3ReadOnlyRole",
    RoleSessionName="AccessS3",
    DurationSeconds=3600
)

# Use temporary credentials to access S3 bucket in Account B
s3_client = boto3.client(
    's3',
    aws_access_key_id=response['Credentials']['AccessKeyId'],
    aws_secret_access_key=response['Credentials']['SecretAccessKey'],
    aws_session_token=response['Credentials']['SessionToken']
)
```

---

### Summary:
- **AWS STS** is essential for granting temporary, limited-privilege credentials for various use cases like cross-account access, federated access, or short-lived credentials for IAM users.
- It integrates well with both programmatic access via SDKs like **Boto3** and CLI, allowing flexibility in granting temporary credentials while maintaining security.

By leveraging IAM roles with **STS**, you can enhance security by minimizing the need for long-lived credentials, while still granting access for specific tasks.
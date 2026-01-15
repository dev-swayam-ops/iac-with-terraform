# Module 12: Security and Policy as Code - Cheatsheet

## AWS Secrets Manager Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `create-secret` | Store new secret | `aws secretsmanager create-secret --name prod/password --secret-string value` |
| `get-secret-value` | Retrieve secret | `aws secretsmanager get-secret-value --secret-id prod/password` |
| `describe-secret` | Get secret metadata | `aws secretsmanager describe-secret --secret-id prod/password` |
| `rotate-secret` | Enable rotation | `aws secretsmanager rotate-secret --secret-id prod/password --rotation-rules AutomaticallyAfterDays=30` |
| `delete-secret` | Delete secret | `aws secretsmanager delete-secret --secret-id prod/password` |
| `put-secret-value` | Update secret | `aws secretsmanager put-secret-value --secret-id prod/password --secret-string newvalue` |

## AWS Vault Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `vault operator init` | Initialize Vault | `vault operator init -key-shares=3 -key-threshold=2` |
| `vault login` | Authenticate | `vault login -method=userpass username=user password=pass` |
| `vault secrets enable` | Enable secret engine | `vault secrets enable kv` |
| `vault write` | Store secret | `vault write secret/db password=secret` |
| `vault read` | Retrieve secret | `vault read secret/db` |
| `vault policy write` | Create policy | `vault policy write myapp policies/myapp.hcl` |

## Terraform Sensitive Configuration

```hcl
# Mark variable as sensitive
variable "database_password" {
  type      = string
  sensitive = true
}

# Mark output as sensitive
output "api_key" {
  value     = aws_api_key.main.key
  sensitive = true
}

# Use with Vault provider
data "vault_generic_secret" "db_creds" {
  path = "secret/database"
}

# Reference without exposing value
resource "aws_rds_instance" "main" {
  password = data.vault_generic_secret.db_creds.data.password
  # Password never appears in logs
}
```

## Sentinel Policy Syntax

| Element | Purpose | Example |
|---------|---------|---------|
| `rule` | Policy rule definition | `rule { condition }` |
| `import` | Import tfplan data | `import "tfplan/v2" as tfplan` |
| `all` / `any` | Logical operators | `all resources as r { r.type }` |
| `filter` | Filter resources | `filter { resource.type == "aws_instance" }` |
| `main` | Main policy rule | `main = rule { ... }` |

## OPA/Rego Policy Syntax

```rego
package terraform

# Deny rules
deny[msg] {
  resource := input.resource_changes[_]
  resource.type == "aws_db_instance"
  resource.change.after.storage_encrypted != true
  msg := "RDS must be encrypted"
}

# Audit rules (non-blocking)
audit[msg] {
  resource := input.resource_changes[_]
  not resource.change.after.tags.Owner
  msg := sprintf("Resource %s missing Owner tag", [resource.address])
}
```

## IAM Policy for Terraform

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:*",
        "rds:*",
        "s3:*",
        "dynamodb:*"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": [
        "iam:DeleteUser",
        "iam:DeleteRole",
        "ec2:DeleteVpc"
      ],
      "Resource": "*"
    }
  ]
}
```

## CloudTrail Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `create-trail` | Create trail | `aws cloudtrail create-trail --name terraform-audit --s3-bucket-name logs` |
| `start-logging` | Enable logging | `aws cloudtrail start-logging --trail-name terraform-audit` |
| `describe-trails` | View trails | `aws cloudtrail describe-trails --trail-name terraform-audit` |
| `lookup-events` | Query events | `aws cloudtrail lookup-events --lookup-attributes AttributeKey=Username,AttributeValue=terraform` |

## Checkov Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `checkov -d` | Scan directory | `checkov -d . --framework terraform` |
| `checkov --check` | Run specific check | `checkov -d . --check CKV_AWS_1` |
| `checkov --skip-check` | Skip check | `checkov -d . --skip-check CKV_AWS_111` |
| `checkov -o json` | JSON output | `checkov -d . -o json > report.json` |

## Terraform State Security

```bash
# Encrypt state at rest
aws s3api put-bucket-encryption \
  --bucket terraform-state \
  --server-side-encryption-configuration \
    Rules=[{ApplyServerSideEncryptionByDefault={SSEAlgorithm=aws:kms}}]

# Enable versioning for recovery
aws s3api put-bucket-versioning \
  --bucket terraform-state \
  --versioning-configuration Status=Enabled

# Block public access
aws s3api put-public-access-block \
  --bucket terraform-state \
  --public-access-block-configuration BlockPublicAcls=true
```

## Policy Evaluation Commands

```bash
# Test Sentinel policy
sentinel apply -trace policies/require_encryption.sentinel

# Evaluate OPA policy
opa eval -d policies/ -i tfplan.json 'data.terraform.deny'

# Run Checkov scan
checkov -d . --framework terraform --check CKV_AWS_1

# Security audit
git secrets scan --all
tflint --format json > issues.json
```

## Common Security Issues & Fixes

| Issue | Check | Fix |
|-------|-------|-----|
| Hardcoded password | `grep -r password` | Use Secrets Manager |
| Unencrypted RDS | `checkov --check CKV_AWS_16` | Add `storage_encrypted = true` |
| Public S3 bucket | `checkov --check CKV_AWS_56` | Block public access |
| Missing IAM MFA | `checkov --check CKV_AWS_40` | Require MFA in policy |

## Best Practices

1. **Secrets**: Always use Secrets Manager, Vault, or similar
2. **IAM**: Implement least-privilege principle
3. **Encryption**: Enable encryption for all data storage
4. **Audit**: Enable CloudTrail for all activities
5. **Scanning**: Run checkov before every deployment
6. **Policies**: Enforce policies via Sentinel or OPA
7. **Rotation**: Rotate credentials every 90 days
8. **Compliance**: Run compliance audits quarterly

## Integration Points

```yaml
# GitHub Actions security checks
- name: Security Scan
  run: checkov -d . --framework terraform

- name: Secrets Scan
  run: git secrets scan --all

- name: Policy Check
  run: opa eval -d policies/ -i tfplan.json 'data.terraform'
```

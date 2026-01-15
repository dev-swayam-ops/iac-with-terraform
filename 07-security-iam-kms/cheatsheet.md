# Cheatsheet: Security (IAM and KMS)

## IAM Role Creation

| Component | Terraform Type | Purpose | Example |
|-----------|----------------|---------|---------|
| Role | `aws_iam_role` | Identity with permissions | assume_role_policy |
| Inline Policy | `aws_iam_role_policy` | Direct policy attachment | policy = jsonencode(...) |
| Instance Profile | `aws_iam_instance_profile` | EC2 role link | role = role.name |
| Policy Attachment | `aws_iam_role_policy_attachment` | Attach managed policy | policy_arn = arn |

## IAM Trust Policy (Assume Role)

### EC2 Service
```hcl
assume_role_policy = jsonencode({
  Version = "2012-10-17"
  Statement = [{
    Effect = "Allow"
    Principal = { Service = "ec2.amazonaws.com" }
    Action = "sts:AssumeRole"
  }]
})
```

### Lambda Service
```hcl
Principal = { Service = "lambda.amazonaws.com" }
```

### Specific User
```hcl
Principal = { AWS = "arn:aws:iam::ACCOUNT:user/username" }
```

### Cross-Account
```hcl
Principal = { AWS = "arn:aws:iam::OTHER-ACCOUNT:root" }
Condition = {
  StringEquals = { "sts:ExternalId" = "unique-id" }
}
```

## IAM Policy Statement

| Element | Purpose | Example |
|---------|---------|---------|
| Effect | Allow/Deny | "Allow" |
| Principal | Who | `{"Service": "ec2.amazonaws.com"}` |
| Action | What | `["s3:GetObject"]` |
| Resource | Where | `["arn:aws:s3:::bucket/*"]` |
| Condition | When | IP address, time, MFA |

## Policy Document Data Source

```hcl
data "aws_iam_policy_document" "app" {
  statement {
    effect = "Allow"
    actions = ["s3:GetObject"]
    resources = ["arn:aws:s3:::bucket/*"]
    
    condition {
      test     = "IpAddress"
      variable = "aws:SourceIp"
      values   = ["203.0.113.0/32"]
    }
  }
}
```

## Common Conditions

| Condition | Example | Purpose |
|-----------|---------|---------|
| IpAddress | `aws:SourceIp` | Restrict by IP |
| StringEquals | `aws:username` | Restrict by username |
| Bool | `aws:MultiFactorAuthPresent` | Require MFA |
| DateGreaterThan | `aws:CurrentTime` | Time-based access |
| StringLike | `aws:userid` | Pattern matching |
| NumericLessThan | `aws:SessionDuration` | Session limits |

## KMS Key Management

| Resource | Purpose | Key Attributes |
|----------|---------|----------------|
| `aws_kms_key` | Customer-managed key | description, enable_key_rotation |
| `aws_kms_alias` | Easy reference | name, target_key_id |
| `aws_kms_grant` | Fine-grained permissions | grantee_principal, operations |

## KMS Key Policy

```hcl
data "aws_iam_policy_document" "kms" {
  statement {
    sid    = "Enable IAM policies"
    effect = "Allow"
    principals {
      type        = "AWS"
      identifiers = ["arn:aws:iam::ACCOUNT:root"]
    }
    actions   = ["kms:*"]
    resources = ["*"]
  }
  
  statement {
    sid    = "Allow app role"
    effect = "Allow"
    principals {
      type        = "AWS"
      identifiers = [aws_iam_role.app.arn]
    }
    actions = [
      "kms:Decrypt",
      "kms:GenerateDataKey",
      "kms:DescribeKey"
    ]
    resources = ["*"]
  }
}
```

## KMS Operations

| Action | Purpose |
|--------|---------|
| `kms:Encrypt` | Encrypt plaintext |
| `kms:Decrypt` | Decrypt ciphertext |
| `kms:GenerateDataKey` | Create unique data key |
| `kms:CreateGrant` | Grant permissions |
| `kms:DescribeKey` | Get key metadata |

## Least Privilege Examples

### S3 Read-Only
```hcl
Effect = "Allow"
Action = ["s3:GetObject", "s3:ListBucket"]
Resource = ["arn:aws:s3:::app-bucket/*", "arn:aws:s3:::app-bucket"]
```

### DynamoDB Query
```hcl
Effect = "Allow"
Action = ["dynamodb:Query", "dynamodb:GetItem"]
Resource = ["arn:aws:dynamodb:*:ACCOUNT:table/app-*"]
```

### RDS Access
```hcl
Effect = "Allow"
Action = ["rds-db:connect"]
Resource = ["arn:aws:rds-db:region:ACCOUNT:dbuser:cluster-id/*"]
```

## IAM User Management

| Resource | Purpose |
|----------|---------|
| `aws_iam_user` | IAM user |
| `aws_iam_user_login_profile` | Console credentials |
| `aws_iam_user_policy` | Inline policy |
| `aws_iam_user_policy_attachment` | Managed policy |
| `aws_iam_virtual_mfa_device` | MFA device |
| `aws_iam_access_key` | Programmatic credentials |

## CloudTrail for Audit

```hcl
resource "aws_cloudtrail" "main" {
  name                          = "app-audit"
  s3_bucket_name                = aws_s3_bucket.audit.id
  include_global_service_events = true
  is_multi_region_trail         = true
  enable_log_file_validation    = true
}
```

## Secrets Management

| Service | Use Case | Integration |
|---------|----------|-------------|
| AWS Secrets Manager | Rotate secrets | `data.aws_secretsmanager_secret` |
| Parameter Store | Configuration | `data.aws_ssm_parameter` |
| KMS | Encryption keys | Encrypt secrets at rest |

## Access Rights Hierarchy

```
AWS Account Root (most powerful)
  ↓
IAM User/Role with permissions
  ↓
Actions restricted by policies
  ↓
Conditions further restrict
```

## Common IAM Patterns

### EC2 with S3 Access
```hcl
module "app_iam" {
  source = "./modules/app_iam"
  app_name = "web"
  allowed_actions = ["s3:*"]
  allowed_resources = ["arn:aws:s3:::app-*"]
}
```

### Cross-Account Access
```hcl
# Account A
role with Principal = Account B

# Account B
user can assume role in Account A
```

### Service-to-Service
```hcl
Lambda assumes role → accesses DynamoDB
EC2 assumes role → accesses S3
```

## Best Practices

| Practice | Benefit |
|----------|---------|
| Use roles not keys | Temporary credentials |
| Least privilege | Minimize damage if compromised |
| Resource-specific | Limit scope of access |
| Conditions | Add layers of security |
| Key rotation | KMS rotates every year |
| Enable MFA | Protects from compromised credentials |
| CloudTrail logging | Audit all API calls |
| Policy document data source | Version control policies |

## Debugging IAM Issues

| Problem | Check |
|---------|-------|
| AssumeRole fails | Trust policy principals |
| Permission denied | Inline + managed policies |
| KMS decrypt fails | Key policy + role ARN |
| Service can't assume | Principal in trust policy |

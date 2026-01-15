# Cheatsheet: State and Backends

## State Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `terraform state list` | List all resources in state | `terraform state list` |
| `terraform state show resource` | Show resource attributes | `terraform state show aws_instance.web` |
| `terraform state rm resource` | Remove resource from state | `terraform state rm aws_instance.old` |
| `terraform state mv old new` | Rename/move resource | `terraform state mv aws_s3_bucket.app aws_s3_bucket.new` |
| `terraform state pull` | Download remote state | `terraform state pull > backup.tfstate` |
| `terraform state push file` | Upload state file | `terraform state push backup.tfstate` |
| `terraform refresh` | Sync state with AWS | `terraform refresh` |

## Backend Configuration

### S3 Backend
```hcl
terraform {
  backend "s3" {
    bucket         = "terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

### Terraform Cloud Backend
```hcl
terraform {
  cloud {
    organization = "my-org"
    
    workspaces {
      name = "production"
    }
  }
}
```

### Local Backend (default)
```hcl
terraform {
  backend "local" {
    path = "terraform.tfstate"
  }
}
# Same as no backend block specified
```

## Backend Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `terraform init` | Initialize backend | `terraform init` |
| `terraform init -migrate-state` | Migrate state to new backend | `terraform init -migrate-state` |
| `terraform init -reconfigure` | Reconfigure backend | `terraform init -reconfigure` |
| `terraform backend config key=value` | Override backend settings | `terraform init -backend-config="bucket=new-bucket"` |

## State File (.gitignore)

```gitignore
# Terraform state
*.tfstate
*.tfstate.*

# Terraform lock
.terraform.lock.hcl

# Terraform directory
.terraform/

# Plan files
*.tfplan

# Variable files (if containing secrets)
*.tfvars
!*.tfvars.example

# Backup files
*.backup
*.swp
```

## State File Security Best Practices

| Practice | Implementation |
|----------|-----------------|
| Remote state | Use S3, Terraform Cloud, or other remote backend |
| Encryption | Enable `encrypt = true` in S3 backend config |
| Versioning | Enable S3 versioning for recovery |
| Access control | Use IAM policies to restrict state access |
| Locking | Use DynamoDB or Terraform Cloud for locking |
| Backup | Enable S3 MFA delete, use cross-region replication |

## S3 Backend Bucket Setup

### Terraform configuration to create backend infrastructure:
```hcl
resource "aws_s3_bucket" "terraform_state" {
  bucket = "tf-state-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_dynamodb_table" "terraform_locks" {
  name           = "terraform-locks"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "LockID"
  
  attribute {
    name = "LockID"
    type = "S"
  }
}

data "aws_caller_identity" "current" {}
```

## State File Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| `Error acquiring lock` | Another user applying | Wait or check DynamoDB for locks |
| `State file corrupted` | Interrupted apply or bad edit | Restore from S3 version history |
| `Resource missing from state` | Resource deleted outside Terraform | Run `terraform refresh` or `terraform import` |
| `State drift detected` | Manual changes in AWS Console | Run `terraform refresh` then `terraform plan` |
| `Permissions denied to backend` | IAM policy missing | Add S3 and DynamoDB permissions |

## State Lock Details

| Item | Description |
|------|-------------|
| Lock held by | DynamoDB item with unique LockID |
| Lock timeout | Configurable, default 0 (no timeout) |
| Lock released | Automatically when apply/destroy completes |
| Manual unlock | `terraform force-unlock <lock-id>` (dangerous!) |

## Common State Operations

### Backup state before major changes:
```bash
terraform state pull > backup.tfstate
```

### Restore from backup:
```bash
terraform state push backup.tfstate
```

### Move resource to different state:
```bash
terraform state mv aws_instance.old aws_instance.new
```

### Check state without modifying:
```bash
terraform state list
terraform state show resource_type.name
terraform state pull | jq '.resources[] | select(.type == "aws_instance")'
```

### Refresh state from AWS:
```bash
terraform refresh
```

### Remove resource (keep AWS resource):
```bash
terraform state rm aws_instance.example
```

## Remote Backend Comparison

| Backend | Best For | Lock Support | Free |
|---------|----------|--------------|------|
| Local | Single user, development | No | Yes |
| S3 | AWS teams | Yes (with DynamoDB) | Minimal cost |
| Terraform Cloud | Any team | Yes | Yes (up to 2 users) |
| Terraform Enterprise | Enterprise | Yes | No |
| Azure Blob | Azure teams | Yes | Minimal cost |
| GCS | GCP teams | Yes | Minimal cost |

## AWS IAM Policy for State Backend

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketVersioning"
      ],
      "Resource": "arn:aws:s3:::terraform-state-bucket"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::terraform-state-bucket/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:DeleteItem"
      ],
      "Resource": "arn:aws:dynamodb:region:account:table/terraform-locks"
    }
  ]
}
```

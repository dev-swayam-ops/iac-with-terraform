# 03 - State and Backends

## What You'll Learn
- Understanding Terraform state files and their critical importance
- Local vs. remote state storage
- Configuring S3 backend with state locking
- Handling state across teams and environments
- State file security and access control
- Migrating state between backends
- Troubleshooting state issues

## Prerequisites
- Completed **02-terraform-language-hcl** module
- Understanding of HCL syntax and expressions
- AWS account with S3 and DynamoDB access
- Knowledge of terraform init, plan, apply workflow

## Key Concepts

### State File
JSON database recording resource attributes and metadata. Critical for Terraform operation.

### Local Backend
Default backend storing state as `terraform.tfstate` in working directory. Not safe for teams.

### Remote Backend
Centralized state storage (S3, Terraform Cloud, etc.). Essential for team collaboration.

### State Locking
Prevents concurrent modifications when using remote backends with DynamoDB support.

### State File Structure
Contains resource metadata, outputs, variables, and provider config. Never edit manually.

### Sensitive Data in State
Passwords, API keys stored unencrypted in state. Secure backend access is critical.

## Hands-on Lab: Migrate from Local to S3 Backend

### Step 1: Create Local Infrastructure
```bash
mkdir -p ~/terraform-learning/03-state-lab
cd ~/terraform-learning/03-state-lab
```

**File: main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "app_data" {
  bucket = "app-data-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name = "AppData"
  }
}

data "aws_caller_identity" "current" {}
```

**File: outputs.tf**
```hcl
output "bucket_name" {
  value = aws_s3_bucket.app_data.id
}
```

### Step 2: Initialize with Local State
```bash
terraform init
terraform apply -auto-approve
```

**Expected Output:**
```
terraform.tfstate file created in current directory
Outputs:
bucket_name = "app-data-123456789012"
```

### Step 3: Inspect Local State
```bash
terraform state list
terraform state show aws_s3_bucket.app_data
cat terraform.tfstate
```

### Step 4: Create S3 Backend Infrastructure
**File: backend-setup.tf**
```hcl
# This creates the infrastructure TO HOLD state (separate from app resources)
resource "aws_s3_bucket" "terraform_state" {
  bucket = "terraform-state-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name = "TerraformState"
  }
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

resource "aws_dynamodb_table" "terraform_state_lock" {
  name           = "terraform-state-lock"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "LockID"
  
  attribute {
    name = "LockID"
    type = "S"
  }
}
```

**Initialize backend infrastructure:**
```bash
# First, create JUST the backend (separate from app state)
terraform init
terraform apply -target=aws_s3_bucket.terraform_state -target=aws_dynamodb_table.terraform_state_lock
```

### Step 5: Configure Remote Backend
**File: terraform.tf** (new file for backend config)
```hcl
terraform {
  backend "s3" {
    bucket         = "terraform-state-YOUR-ACCOUNT-ID"
    key            = "app/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

### Step 6: Migrate State
```bash
# Terraform asks if you want to copy state to remote backend
terraform init

# Type 'yes' when prompted
# Output: Successfully configured the backend "s3"!
```

### Step 7: Verify Remote State
```bash
# State should now be remote
terraform state list
terraform state show aws_s3_bucket.app_data

# Check S3 bucket
aws s3 ls s3://terraform-state-YOUR-ACCOUNT-ID/app/
```

**Expected Output:**
```
2024-01-15 12:30:45       12345 terraform.tfstate
```

### Step 8: Test State Locking
```bash
# Open two terminals in same directory and run:
# Terminal 1:
terraform apply -auto-approve -lock-timeout=10s

# Terminal 2 (while Terminal 1 is running):
terraform apply -auto-approve
# Should wait for lock release
```

## Validation
✅ Local state file created initially
✅ S3 bucket and DynamoDB table created
✅ State successfully migrated to S3
✅ terraform state list shows resources
✅ State file exists in S3 bucket
✅ State locking prevents concurrent access

## Cleanup
```bash
# Remove state file from S3
aws s3 rm s3://terraform-state-YOUR-ACCOUNT-ID/app/terraform.tfstate

# Destroy DynamoDB and S3 backend infrastructure
terraform destroy -target=aws_dynamodb_table.terraform_state_lock
terraform destroy -target=aws_s3_bucket.terraform_state

# Destroy app resources
terraform destroy

# Remove local state files
rm -f terraform.tfstate*
rm -rf .terraform/
```

## Common Mistakes
1. **Storing state in git** - Always use .gitignore for .tfstate files
2. **Not enabling S3 versioning** - Can't recover corrupted state
3. **No encryption on state** - Sensitive data exposed
4. **Sharing state files directly** - Use remote backends instead
5. **Editing state manually** - Always use terraform state commands
6. **Forgetting state locking** - Race conditions in team environments

## Troubleshooting
| Issue | Solution |
|-------|----------|
| `Error: storage is locked by other process` | Another user applying; wait or check locks |
| `state file is corrupted` | Check S3 version history, restore previous version |
| `Access Denied to S3 bucket` | Verify IAM permissions for backend bucket |
| `terraform state list returns empty` | State not migrated; check backend config |

## Next Steps
→ Move to **04-modules-and-reusability** to organize code with modules!

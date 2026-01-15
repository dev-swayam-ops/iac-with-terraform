# Solutions: State and Backends

## Solution 1: Understand State File Structure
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

resource "aws_s3_bucket" "example" {
  bucket = "learning-bucket-${data.aws_caller_identity.current.account_id}"
}

data "aws_caller_identity" "current" {}
```

**Commands:**
```bash
terraform init
terraform apply -auto-approve

# View state structure
cat terraform.tfstate | jq . | head -50
```

**State File Sections:**
- `version`: Terraform version that created state
- `terraform_version`: Version used
- `serial`: Increment counter for each change
- `lineage`: Unique ID for state file
- `resources`: Array of created resources with attributes

**Explanation:** State file is JSON containing complete resource metadata. Never store in version control.

## Solution 2: Inspect State with Commands
**File: main.tf**
```hcl
resource "aws_s3_bucket" "app" {
  bucket = "app-bucket-${data.aws_caller_identity.current.account_id}"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "main" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "us-east-1a"
}

data "aws_caller_identity" "current" {}
```

**Commands:**
```bash
# List all resources in state
terraform state list
# Output:
# aws_s3_bucket.app
# aws_subnet.main
# aws_vpc.main

# Show specific resource
terraform state show aws_s3_bucket.app
# Output detailed attributes

# Get specific attribute
terraform output -json | jq .

# List with filtering
terraform state list | grep vpc
```

**Explanation:** State commands allow querying infrastructure without AWS CLI. Useful for automation and troubleshooting.

## Solution 3: Sensitive Data in State
**File: variables.tf**
```hcl
variable "db_password" {
  type        = string
  default     = "MySecurePassword123"
  sensitive   = true
  description = "Database password"
}
```

**File: main.tf**
```hcl
resource "aws_secretsmanager_secret" "db" {
  name = "prod/db/password"
  
  tags = {
    Password = var.db_password  # Shown as (sensitive)
  }
}
```

**Test:**
```bash
terraform apply

# Output shows: Password = (sensitive)
# But check state file:
cat terraform.tfstate | grep -i password
# Reveals actual password value!

# Lesson: sensitive flag only hides from console output
# Never store secrets in state; use AWS Secrets Manager instead
```

**Explanation:** Sensitive values are hidden from apply output but still stored plaintext in state. Use remote encrypted backends and proper secret management.

## Solution 4: .gitignore for State Files
**File: .gitignore**
```
# Terraform state files
*.tfstate
*.tfstate.*
*.tfstate.*.backup

# Terraform lock file
.terraform.lock.hcl

# Terraform directory
.terraform/

# Terraform plan files
*.tfplan
*.out

# Local environment variables
.env
.tfvars

# IDE
.vscode/
.idea/
*.swp

# OS
.DS_Store
Thumbs.db
```

**Commands:**
```bash
git init
git add .gitignore
git commit -m "Add .gitignore for Terraform"

# Verify state files ignored
git status
# terraform.tfstate should NOT appear

# Add and commit other files
git add *.tf
git commit -m "Add Terraform configuration"
```

**Explanation:** .gitignore prevents accidentally committing sensitive state files. Review before any git push.

## Solution 5: Create S3 Backend Bucket
**File: backend.tf**
```hcl
resource "aws_s3_bucket" "terraform_state" {
  bucket = "terraform-state-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name    = "Terraform State"
    Purpose = "State Storage"
  }
}

# Enable versioning for recovery
resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

# Enable encryption at rest
resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# Block public access
resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

data "aws_caller_identity" "current" {}
```

**Output:**
```hcl
output "state_bucket_name" {
  value = aws_s3_bucket.terraform_state.id
}
```

**Commands:**
```bash
terraform apply -auto-approve
terraform output state_bucket_name
# Output: terraform-state-123456789012
```

**Explanation:** Backend bucket needs versioning (for recovery) and encryption (for security). Block public access to prevent unauthorized access.

## Solution 6: Setup DynamoDB State Lock
**File: backend.tf (add)**
```hcl
resource "aws_dynamodb_table" "terraform_state_lock" {
  name           = "terraform-state-lock"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "LockID"
  
  attribute {
    name = "LockID"
    type = "S"
  }
  
  tags = {
    Name    = "Terraform State Lock"
    Purpose = "State Locking"
  }
}
```

**Commands:**
```bash
terraform apply -auto-approve

# Verify table created
aws dynamodb describe-table --table-name terraform-state-lock
# Output shows table is ACTIVE

terraform output
# Shows table name for backend configuration
```

**Explanation:** DynamoDB provides distributed locks preventing concurrent state modifications. Essential for team environments.

## Solution 7: Configure S3 Backend
**File: terraform.tf**
```hcl
terraform {
  backend "s3" {
    bucket         = "terraform-state-123456789012"  # Use actual account ID
    key            = "app/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

**Migration Commands:**
```bash
# Run init to detect backend configuration
terraform init

# Output:
# backend "s3" configured successfully
# Initializing the backend...
# Acquiring state lock... (if using DynamoDB)
# Do you want to copy existing state to backend? yes

# Verify remote state
terraform state list
# Shows resources from remote backend

# Check S3
aws s3 ls s3://terraform-state-123456789012/app/
# Output: terraform.tfstate file present
```

**Explanation:** After backend configuration, state is managed remotely. Local terraform.tfstate becomes unnecessary.

## Solution 8: State Lock Testing
**File: main.tf**
```hcl
resource "aws_s3_bucket" "demo" {
  bucket = "demo-bucket-${data.aws_caller_identity.current.account_id}"
}

data "aws_caller_identity" "current" {}
```

**Test Scenario:**
```bash
# Terminal 1: Start long-running apply
terraform apply -auto-approve -lock-timeout=60s &

# Terminal 2 (while Terminal 1 running): Try to apply
terraform apply -auto-approve
# Output: Acquiring state lock...
# Waits for Terminal 1 to finish

# When Terminal 1 finishes, Terminal 2 proceeds
# This prevents state corruption from concurrent changes
```

**Explanation:** Locks prevent two users from modifying state simultaneously. Lock held in DynamoDB during apply.

## Solution 9: Backup and Restore State
**File: main.tf (with 2 resources)**
```hcl
resource "aws_s3_bucket" "prod" {
  bucket = "prod-bucket-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket" "backup_store" {
  bucket = "backup-bucket-${data.aws_caller_identity.current.account_id}"
}

data "aws_caller_identity" "current" {}
```

**Backup Commands:**
```bash
# Apply initial state
terraform apply -auto-approve

# Create backup
cp terraform.tfstate terraform.tfstate.backup
cp terraform.tfstate terraform.tfstate.$(date +%Y%m%d_%H%M%S)

# Make a change (modify resource)
# ... edit main.tf and apply
terraform apply -auto-approve

# Restore from backup
cp terraform.tfstate.backup terraform.tfstate
terraform apply -auto-approve -refresh-only
# State reverted to backed-up version

# For S3 backend, use version history
aws s3api list-object-versions --bucket terraform-state-ID
aws s3api get-object --bucket terraform-state-ID \
  --key app/terraform.tfstate \
  --version-id VERSION_ID terraform.tfstate.old
```

**Explanation:** Local backups and S3 versioning provide recovery options if state becomes corrupted.

## Solution 10: State File Troubleshooting
**File: main.tf**
```hcl
resource "aws_s3_bucket" "app" {
  bucket = "app-bucket-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket" "logs" {
  bucket = "logs-bucket-${data.aws_caller_identity.current.account_id}"
}

data "aws_caller_identity" "current" {}
```

**Scenario 1: Resource deleted outside Terraform**
```bash
# Create resources
terraform apply -auto-approve

# Manually delete "logs" bucket via AWS Console
aws s3 rb s3://logs-bucket-123456789012

# Check state (still thinks it exists)
terraform plan
# Shows: aws_s3_bucket.logs still in state

# Sync state with reality
terraform refresh
# Updates state to match AWS reality

# Now plan shows empty (resource deleted)
terraform plan
```

**Scenario 2: Remove resource from state**
```bash
# After deleting app-bucket manually
aws s3 rb s3://app-bucket-123456789012

# Remove from state without destroying (already deleted)
terraform state rm aws_s3_bucket.app
# Output: Removed aws_s3_bucket.app from state

# Verify
terraform state list
# aws_s3_bucket.logs remains; app is gone

# Plan shows no changes
terraform plan
```

**Explanation:** `terraform refresh` syncs state with AWS. `terraform state rm` removes resource from state without destroying it (useful for already-deleted resources).

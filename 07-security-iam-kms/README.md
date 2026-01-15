# 07 - Security (IAM and KMS)

## What You'll Learn
- IAM principals (users, roles, service accounts)
- IAM policies: identity-based and resource-based
- Least privilege access principles
- Assume role patterns and trust relationships
- AWS KMS key management and encryption
- Secrets management best practices
- Audit and compliance with CloudTrail

## Prerequisites
- Completed **06-networking-vpc-modules** module
- AWS security fundamentals
- Understanding of IAM concepts
- JSON policy knowledge
- Terraform modules mastery

## Key Concepts

### IAM Role
Identity with permissions; assumed by principals (users, services).

### IAM Policy
JSON document defining permissions; attached to roles/users.

### Least Privilege
Grant minimum permissions needed for task.

### Assume Role
Process of taking on role identity with its permissions.

### KMS Keys
Customer-managed encryption keys for data protection.

### Service Principal
AWS service (EC2, Lambda) that assumes role.

## Hands-on Lab: Create Secure Application IAM

### Step 1: Create IAM Roles Module
**File: modules/iam/variables.tf**
```hcl
variable "environment" {
  type = string
}

variable "app_name" {
  type = string
}

variable "enable_mfa" {
  type    = bool
  default = false
}
```

### Step 2: Create Application Role
**File: modules/iam/main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# Trust policy for EC2
data "aws_iam_policy_document" "assume_role" {
  statement {
    effect = "Allow"
    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
    actions = ["sts:AssumeRole"]
  }
}

# Application role
resource "aws_iam_role" "app" {
  name               = "${var.app_name}-${var.environment}-role"
  assume_role_policy = data.aws_iam_policy_document.assume_role.json
  
  tags = { Name = "${var.app_name}-app-role" }
}

# Permission policy for app tier
data "aws_iam_policy_document" "app_policy" {
  statement {
    effect = "Allow"
    actions = [
      "s3:GetObject",
      "s3:PutObject"
    ]
    resources = [
      "arn:aws:s3:::${var.app_name}-data/*"
    ]
  }
  
  statement {
    effect = "Allow"
    actions = [
      "kms:Decrypt",
      "kms:GenerateDataKey"
    ]
    resources = ["arn:aws:kms:*:*:key/*"]
    condition {
      test     = "StringEquals"
      variable = "kms:ViaService"
      values   = ["s3.*.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy" "app" {
  name   = "${var.app_name}-policy"
  role   = aws_iam_role.app.id
  policy = data.aws_iam_policy_document.app_policy.json
}

# Instance profile for EC2
resource "aws_iam_instance_profile" "app" {
  name = "${var.app_name}-${var.environment}-profile"
  role = aws_iam_role.app.name
}
```

### Step 3: Create KMS Key Module
**File: modules/kms/main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# KMS Key
resource "aws_kms_key" "main" {
  description             = "KMS key for ${var.app_name}"
  deletion_window_in_days = 10
  enable_key_rotation     = true
  
  policy = data.aws_iam_policy_document.kms_policy.json
  
  tags = { Name = "${var.app_name}-key" }
}

resource "aws_kms_alias" "main" {
  name          = "alias/${var.app_name}-${var.environment}"
  target_key_id = aws_kms_key.main.key_id
}

# KMS Policy
data "aws_iam_policy_document" "kms_policy" {
  statement {
    sid    = "Enable IAM policies"
    effect = "Allow"
    principals {
      type        = "AWS"
      identifiers = ["arn:aws:iam::${data.aws_caller_identity.current.account_id}:root"]
    }
    actions   = ["kms:*"]
    resources = ["*"]
  }
  
  statement {
    sid    = "Allow app role"
    effect = "Allow"
    principals {
      type        = "AWS"
      identifiers = [var.app_role_arn]
    }
    actions = [
      "kms:Decrypt",
      "kms:GenerateDataKey",
      "kms:DescribeKey"
    ]
    resources = ["*"]
  }
}

data "aws_caller_identity" "current" {}

variable "app_name" {
  type = string
}

variable "environment" {
  type = string
}

variable "app_role_arn" {
  type = string
}

output "key_id" {
  value = aws_kms_key.main.id
}

output "key_arn" {
  value = aws_kms_key.main.arn
}
```

### Step 4: Root Configuration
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

module "iam" {
  source       = "./modules/iam"
  app_name     = "myapp"
  environment  = "production"
}

module "kms" {
  source       = "./modules/kms"
  app_name     = "myapp"
  environment  = "production"
  app_role_arn = module.iam.app_role_arn
}
```

**File: outputs.tf**
```hcl
output "app_role_arn" {
  value = module.iam.app_role_arn
}

output "kms_key_id" {
  value = module.kms.key_id
}
```

### Step 5: Deploy
```bash
mkdir -p ~/terraform-learning/07-security-lab
cd ~/terraform-learning/07-security-lab
mkdir -p modules/iam modules/kms

# Copy files above

terraform init
terraform plan
terraform apply -auto-approve
```

**Expected Output:**
```
module.iam.aws_iam_role.app: Creating...
module.iam.aws_iam_role_policy.app: Creating...
module.kms.aws_kms_key.main: Creating...
module.kms.aws_kms_alias.main: Creating...

Outputs:
app_role_arn = "arn:aws:iam::123456789012:role/myapp-production-role"
kms_key_id = "arn:aws:kms:us-east-1:123456789012:key/..."
```

## Validation
✅ IAM role created with correct trust relationship
✅ Permission policy attached to role
✅ Instance profile created and linked
✅ KMS key created with rotation enabled
✅ KMS alias accessible
✅ Key policy allows app role access
✅ All resources properly tagged

## Cleanup
```bash
terraform destroy -auto-approve
```

## Common Mistakes
1. **Missing trust relationship** - Role must trust EC2 service
2. **Overly permissive policies** - Always use least privilege
3. **KMS policy locked** - Account root must have access
4. **Hardcoded account ID** - Use data.aws_caller_identity
5. **Missing resource condition** - Restrict to specific resources

## Troubleshooting
| Issue | Solution |
|-------|----------|
| `AssumeRoleUnauthorizedOperation` | Verify trust policy principals |
| `AccessDenied on KMS decrypt` | Add app role to KMS policy |
| `Invalid principal in policy` | Check role ARN format |
| `Key in wrong state` | Verify key not scheduled for deletion |

## Next Steps
→ Apply security patterns to all infrastructure modules!

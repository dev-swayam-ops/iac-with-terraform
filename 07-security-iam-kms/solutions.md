# Solutions: Security (IAM and KMS)

## Solution 1: Create IAM Role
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

resource "aws_iam_role" "myapp" {
  name = "myapp-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Service = "ec2.amazonaws.com"
      }
      Action = "sts:AssumeRole"
    }]
  })
}

output "role_arn" {
  value = aws_iam_role.myapp.arn
}
```

**Explanation:** Trust policy allows EC2 service to assume this role.

## Solution 2: Attach IAM Policy
**File: main.tf (add)**
```hcl
resource "aws_iam_role_policy" "s3_access" {
  name   = "s3-read-access"
  role   = aws_iam_role.myapp.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = [
        "s3:GetObject",
        "s3:ListBucket"
      ]
      Resource = [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }]
  })
}
```

**Explanation:** Inline policy attached to role. Allows GetObject only on specific bucket.

## Solution 3: Create Instance Profile
**File: main.tf (add)**
```hcl
resource "aws_iam_instance_profile" "myapp" {
  name = "myapp-profile"
  role = aws_iam_role.myapp.name
}

resource "aws_instance" "app" {
  ami                  = "ami-0c02fb55731490381"
  instance_type        = "t2.micro"
  iam_instance_profile = aws_iam_instance_profile.myapp.name
  
  user_data = base64encode(<<-EOF
    #!/bin/bash
    aws s3 ls s3://my-bucket
  EOF
  )
}
```

**Explanation:** Instance profile links role to EC2. EC2 can call AWS services as the role.

## Solution 4: Use Policy Document
**File: main.tf (refactored)**
```hcl
data "aws_iam_policy_document" "s3_access" {
  statement {
    sid    = "S3ReadAccess"
    effect = "Allow"
    actions = [
      "s3:GetObject",
      "s3:ListBucket"
    ]
    resources = [
      "arn:aws:s3:::my-bucket",
      "arn:aws:s3:::my-bucket/*"
    ]
  }
}

resource "aws_iam_role_policy" "s3" {
  name   = "s3-policy"
  role   = aws_iam_role.myapp.id
  policy = data.aws_iam_policy_document.s3_access.json
}
```

**Explanation:** Policy document is cleaner than jsonencode(). Separates policy logic from role definition.

## Solution 5: Least Privilege Policy
**File: main.tf**
```hcl
data "aws_iam_policy_document" "restricted" {
  statement {
    effect = "Allow"
    actions = [
      "s3:GetObject"
    ]
    resources = [
      "arn:aws:s3:::my-bucket/app-data/*"
    ]
    
    condition {
      test     = "IpAddress"
      variable = "aws:SourceIp"
      values   = ["203.0.113.0/24"]
    }
    
    condition {
      test     = "DateGreaterThan"
      variable = "aws:CurrentTime"
      values   = ["2024-01-15T00:00:00Z"]
    }
    
    condition {
      test     = "Bool"
      variable = "aws:MultiFactorAuthPresent"
      values   = ["true"]
    }
  }
}

resource "aws_iam_role_policy" "restricted" {
  role   = aws_iam_role.myapp.id
  policy = data.aws_iam_policy_document.restricted.json
}
```

**Explanation:** Multiple conditions restrict access: IP, time window, MFA required.

## Solution 6: Create KMS Key
**File: main.tf**
```hcl
resource "aws_kms_key" "myapp" {
  description             = "KMS key for myapp"
  deletion_window_in_days = 10
  enable_key_rotation     = true
  
  tags = {
    Name = "myapp-key"
  }
}

resource "aws_kms_alias" "myapp" {
  name          = "alias/myapp-key"
  target_key_id = aws_kms_key.myapp.key_id
}

output "kms_key_id" {
  value = aws_kms_key.myapp.id
}

output "kms_key_arn" {
  value = aws_kms_key.myapp.arn
}
```

**Explanation:** Key rotation auto-rotates master key annually. Alias provides easy reference.

## Solution 7: Grant KMS Access
**File: main.tf**
```hcl
data "aws_iam_policy_document" "kms_policy" {
  statement {
    sid    = "Enable IAM owner"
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
      identifiers = [aws_iam_role.myapp.arn]
    }
    actions = [
      "kms:Decrypt",
      "kms:GenerateDataKey",
      "kms:DescribeKey"
    ]
    resources = ["*"]
    
    condition {
      test     = "StringEquals"
      variable = "kms:ViaService"
      values   = ["s3.us-east-1.amazonaws.com"]
    }
  }
}

resource "aws_kms_key" "myapp" {
  policy = data.aws_iam_policy_document.kms_policy.json
}

data "aws_caller_identity" "current" {}
```

**Explanation:** KMS policy allows account root + app role. Condition restricts to S3 service.

## Solution 8: Cross-Account IAM Role
**File: main.tf**
```hcl
# Account A (trusting account)
resource "aws_iam_role" "cross_account" {
  name = "cross-account-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        AWS = "arn:aws:iam::ACCOUNT-B-ID:root"  # Other account
      }
      Action = "sts:AssumeRole"
      Condition = {
        StringEquals = {
          "sts:ExternalId" = "unique-external-id"
        }
        Bool = {
          "aws:MultiFactorAuthPresent" = "true"
        }
      }
    }]
  })
}

# Account B (trusting account) - assume the role
resource "aws_sts_assume_role" "cross_account" {
  role_arn           = "arn:aws:iam::ACCOUNT-A-ID:role/cross-account-role"
  role_session_name  = "cross-account-session"
  serial_number      = "arn:aws:iam::ACCOUNT-B-ID:mfa/username"
  token_code         = "123456"  # MFA token
}
```

**Explanation:** External ID prevents confused deputy. MFA adds security layer.

## Solution 9: Create IAM User with MFA
**File: main.tf**
```hcl
resource "aws_iam_user" "admin" {
  name = "admin-user"
}

resource "aws_iam_user_login_profile" "admin" {
  user_name                   = aws_iam_user.admin.name
  password_reset_required     = true
  initial_password            = "TempPass123!@#"  # Use secrets manager in production
}

resource "aws_iam_user_policy_attachment" "admin" {
  user       = aws_iam_user.admin.name
  policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess"
}

resource "aws_iam_virtual_mfa_device" "admin" {
  virtual_device_name = "admin-mfa"
}

output "admin_login_url" {
  value = "https://${data.aws_caller_identity.current.account_id}.signin.aws.amazon.com/console"
}

data "aws_caller_identity" "current" {}
```

**Explanation:** User must change password on first login. Virtual MFA required for console access.

## Solution 10: IAM Module for Applications
**File: modules/app_iam/main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

data "aws_caller_identity" "current" {}

# Role
resource "aws_iam_role" "app" {
  name = "${var.app_name}-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action = "sts:AssumeRole"
    }]
  })
}

# Policy
data "aws_iam_policy_document" "app" {
  statement {
    effect = "Allow"
    actions = var.allowed_actions
    resources = var.allowed_resources
  }
}

resource "aws_iam_role_policy" "app" {
  role   = aws_iam_role.app.id
  policy = data.aws_iam_policy_document.app.json
}

# Instance Profile
resource "aws_iam_instance_profile" "app" {
  role = aws_iam_role.app.name
}

# KMS Key
resource "aws_kms_key" "app" {
  description = "${var.app_name} encryption"
  enable_key_rotation = true
}

resource "aws_kms_alias" "app" {
  name = "alias/${var.app_name}"
  target_key_id = aws_kms_key.app.key_id
}

# Variables
variable "app_name" { type = string }
variable "allowed_actions" { type = list(string) }
variable "allowed_resources" { type = list(string) }

# Outputs
output "role_arn" { value = aws_iam_role.app.arn }
output "instance_profile" { value = aws_iam_instance_profile.app.name }
output "kms_key_id" { value = aws_kms_key.app.id }
```

**Root: main.tf**
```hcl
module "web_iam" {
  source             = "./modules/app_iam"
  app_name           = "web-server"
  allowed_actions    = ["s3:GetObject"]
  allowed_resources  = ["arn:aws:s3:::web-bucket/*"]
}

module "api_iam" {
  source             = "./modules/app_iam"
  app_name           = "api-server"
  allowed_actions    = ["dynamodb:Query", "dynamodb:Scan"]
  allowed_resources  = ["arn:aws:dynamodb:*:*:table/api-*"]
}

module "worker_iam" {
  source             = "./modules/app_iam"
  app_name           = "worker"
  allowed_actions    = ["sqs:ReceiveMessage", "sqs:DeleteMessage"]
  allowed_resources  = ["arn:aws:sqs:*:*:worker-*"]
}
```

**Explanation:** Reusable module provides secure baseline for each application tier.

# Module 12: Security and Policy as Code - Solutions

## Exercise 1: Identify Hardcoded Credentials

**Solution**:
```bash
# Search for common credential patterns
grep -r "password\|secret\|api_key\|token" . --include="*.tf" | grep -v "variable\|output"

# Use specialized scanner
git log -p --all -S 'password\|api_key' -- '*.tf' | head -50

# Check git history for secrets
git secrets scan --all

# Document findings
cat > secrets-audit.txt << 'EOF'
Found hardcoded credentials:
- main.tf:45 - RDS master password
- provider.tf:12 - API token
Remediation: Move to AWS Secrets Manager
EOF
```

**Explanation**: Scanning identifies secrets that need migration to secure storage.

---

## Exercise 2: Create AWS Secrets Manager Secret

**Solution**:
```bash
# Create secret
aws secretsmanager create-secret \
  --name prod/database/password \
  --description "Production database master password" \
  --secret-string "$(openssl rand -base64 32)" \
  --add-replica-regions RegionCode=us-west-2 \
  --tags Key=Environment,Value=production Key=ManagedBy,Value=terraform

# Enable rotation
aws secretsmanager rotate-secret \
  --secret-id prod/database/password \
  --rotation-rules AutomaticallyAfterDays=30

# Verify secret
aws secretsmanager describe-secret --secret-id prod/database/password
```

**Explanation**: Secrets Manager encrypts data by default and supports automatic rotation.

---

## Exercise 3: Create IAM Policy for Terraform User

**Solution**:
```bash
# Create IAM user
aws iam create-user --user-name terraform-ci-user

# Create policy document
cat > terraform-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:*",
        "rds:*",
        "s3:*",
        "iam:CreateRole",
        "iam:PutRolePolicy",
        "iam:AttachRolePolicy"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    },
    {
      "Effect": "Deny",
      "Action": [
        "iam:DeleteUser",
        "iam:DeleteRole",
        "ec2:TerminateInstances"
      ],
      "Resource": "*"
    }
  ]
}
EOF

# Create and attach policy
aws iam create-policy \
  --policy-name TerraformPolicy \
  --policy-document file://terraform-policy.json

aws iam attach-user-policy \
  --user-name terraform-ci-user \
  --policy-arn arn:aws:iam::ACCOUNT:policy/TerraformPolicy

# Create access keys
aws iam create-access-key --user-name terraform-ci-user
```

**Explanation**: Least-privilege policy allows Terraform operations while preventing dangerous actions.

---

## Exercise 4: Enable CloudTrail Audit Logging

**Solution**:
```bash
# Create S3 bucket for logs
aws s3api create-bucket --bucket terraform-audit-logs

# Block public access
aws s3api put-public-access-block \
  --bucket terraform-audit-logs \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# Create CloudTrail
aws cloudtrail create-trail \
  --name terraform-trail \
  --s3-bucket-name terraform-audit-logs \
  --is-multi-region-trail

# Enable logging
aws cloudtrail start-logging --trail-name terraform-trail

# Verify
aws cloudtrail describe-trails --trail-name terraform-trail
# Expected: isMultiRegionTrail: true, hasInsightSelectors: true
```

**Explanation**: CloudTrail logs all API calls for compliance and debugging.

---

## Exercise 5: Implement Sensitive Variable Marking

**Solution**:
```hcl
# variables.tf
variable "db_password" {
  type        = string
  description = "RDS master password"
  sensitive   = true
}

variable "api_token" {
  type        = string
  description = "Third-party API token"
  sensitive   = true
}

# outputs.tf
output "db_endpoint" {
  value       = aws_db_instance.main.endpoint
  description = "Database endpoint"
}

output "db_password" {
  value       = var.db_password
  sensitive   = true
  description = "Database password (hidden)"
}

# main.tf
resource "aws_db_instance" "main" {
  allocated_storage    = 20
  engine              = "postgres"
  instance_class      = "db.t3.micro"
  username            = "admin"
  password            = var.db_password

  # Password NOT in logs
}
```

**Commands to verify**:
```bash
terraform plan -out=tfplan
# Shows: password = <sensitive>

terraform plan -json | jq '.values.password'
# Still redacted in JSON output
```

**Explanation**: Marking variables as sensitive prevents their values from appearing in logs or output.

---

## Exercise 6: Create Sentinel Policy for Encryption

**Solution**:
```sentinel
# policies/require_encryption.sentinel
import "tfplan/v2" as tfplan

# Get all resources of specified types
find_resources_by_type = func(type) {
  resources = []
  for tfplan.resource_changes as _, changes {
    if changes.type == type {
      append(resources, changes)
    }
  }
  return resources
}

# Check RDS encryption
rds_encrypted = rule {
  all find_resources_by_type("aws_db_instance") as rc {
    rc.change.after.storage_encrypted is true
  }
}

# Check S3 encryption
s3_encrypted = rule {
  all find_resources_by_type("aws_s3_bucket") as rc {
    rc.change.after.server_side_encryption_configuration is not null
  }
}

# Check EBS encryption
ebs_encrypted = rule {
  all find_resources_by_type("aws_ebs_volume") as rc {
    rc.change.after.encrypted is true
  }
}

main = rule {
  rds_encrypted and s3_encrypted and ebs_encrypted
}
```

**Explanation**: Sentinel policy blocks infrastructure deployment if encryption requirements not met.

---

## Exercise 7: Implement OPA/Rego Policy

**Solution**:
```rego
# policies/required_tags.rego
package terraform

required_tags = ["Environment", "CostCenter", "Owner"]

deny[msg] {
  resource := input.resource_changes[_]
  resource.change.after.tags == null
  msg := sprintf("Resource %s missing tags", [resource.address])
}

deny[msg] {
  resource := input.resource_changes[_]
  tags := resource.change.after.tags
  tags != null
  missing := [tag | tag := required_tags[_]; not tags[tag]]
  count(missing) > 0
  msg := sprintf("Resource %s missing required tags: %v", [resource.address, missing])
}
```

**Commands to run**:
```bash
# Install OPA
brew install opa

# Convert plan to JSON
terraform plan -out=tfplan
terraform show -json tfplan > tfplan.json

# Evaluate policy
opa eval -d policies/ -i tfplan.json 'data.terraform.deny'
```

**Explanation**: OPA/Rego policies provide flexible rule definitions for infrastructure governance.

---

## Exercise 8: Set Up Vault for Secret Rotation

**Solution**:
```bash
# Initialize Vault
vault operator init
vault operator unseal

# Create database secret engine
vault secrets enable database

# Configure MySQL connection
vault write database/config/my-mysql-database \
  plugin_name=mysql-database-plugin \
  allowed_roles="readonly" \
  connection_url="{{username}}:{{password}}@tcp(db.example.com:3306)/" \
  username="vault" \
  password="vaultpass"

# Create rotating role
vault write database/roles/readonly \
  db_name=my-mysql-database \
  creation_statements="CREATE USER '{{name}}'@'%' IDENTIFIED BY '{{password}}';" \
  default_ttl="1h" \
  max_ttl="24h"
```

```hcl
# Configure Terraform to use Vault
provider "vault" {
  address = "http://vault.example.com:8200"
}

data "vault_generic_secret" "db_creds" {
  path = "database/static-creds/db-user"
}

resource "aws_rds_cluster" "main" {
  master_username = data.vault_generic_secret.db_creds.data.username
  master_password = data.vault_generic_secret.db_creds.data.password
}
```

**Explanation**: Vault automatically rotates credentials on configured schedule.

---

## Exercise 9: Configure Encrypted Remote State

**Solution**:
```bash
# Create S3 bucket with encryption
aws s3api create-bucket --bucket terraform-state-encrypted

# Enable encryption
aws s3api put-bucket-encryption \
  --bucket terraform-state-encrypted \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "aws:kms",
        "KMSMasterKeyID": "arn:aws:kms:region:account:key/id"
      },
      "BucketKeyEnabled": true
    }]
  }'

# Block public access
aws s3api put-public-access-block \
  --bucket terraform-state-encrypted \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true

# Enable versioning
aws s3api put-bucket-versioning \
  --bucket terraform-state-encrypted \
  --versioning-configuration Status=Enabled
```

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "terraform-state-encrypted"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

**Explanation**: KMS encryption ensures state file is encrypted at rest.

---

## Exercise 10: Create Compliance Audit Report

**Solution**:
```bash
#!/bin/bash
# audit.sh - Comprehensive security audit

echo "=== Terraform Security Audit ===" > audit-report.txt

echo -e "\n[1] Code Analysis with Checkov" >> audit-report.txt
checkov -d . --framework terraform --quiet >> audit-report.txt 2>&1

echo -e "\n[2] Secrets Scanning" >> audit-report.txt
git secrets scan >> audit-report.txt 2>&1 || echo "No secrets found" >> audit-report.txt

echo -e "\n[3] State File Analysis" >> audit-report.txt
terraform state list >> audit-report.txt

echo -e "\n[4] IAM Audit" >> audit-report.txt
aws iam get-account-summary >> audit-report.txt

echo -e "\n[5] CloudTrail Status" >> audit-report.txt
aws cloudtrail describe-trails >> audit-report.txt

echo "=== Remediation Summary ===" >> audit-report.txt
grep -E "failed|error|high" audit-report.txt | wc -l | xargs echo "Issues found:"

echo "Audit report: audit-report.txt"
```

**Explanation**: Automated audit report consolidates all security findings with remediation steps.

# Module 12: Security and Policy as Code

## What You'll Learn
- **Secrets Management**: Securing sensitive data in Terraform (credentials, API keys, tokens)
- **IAM Policies**: Implementing least-privilege access for Terraform operations
- **Sentinel Policy**: HashiCorp's policy-as-code language for infrastructure governance
- **OPA/Rego**: Open Policy Agent for organization-wide policy enforcement
- **Compliance Scanning**: Automated compliance checks for regulations (CIS, PCI-DSS)
- **Audit Logging**: Tracking all Terraform changes for compliance and debugging
- **Encryption**: Data encryption at rest and in transit
- **Supply Chain Security**: Securing module sources and dependencies

## Prerequisites
- Completed modules 00-11 (practical Terraform experience)
- Understanding of security concepts and AWS IAM
- Terraform Enterprise/Cloud for Sentinel (optional but recommended)
- OPA CLI installed (for OPA/Rego examples)
- Basic JSON/HCL knowledge

## Key Concepts

### Secrets Management
- Never hardcode credentials in Terraform code
- Use AWS Secrets Manager, HashiCorp Vault, or environment variables
- Encrypt secrets at rest and in transit
- Rotate credentials regularly

### Policy as Code
- Sentinel: Declarative policy language (HashiCorp)
- OPA/Rego: General-purpose policy engine (CNCF)
- Both enforce infrastructure standards automatically
- Prevent non-compliant infrastructure deployment

### Compliance Scanning
- Automated checks against frameworks (CIS, NIST, PCI-DSS)
- Identify misconfigured resources before deployment
- Generate audit reports for compliance teams

### Audit Logging
- CloudTrail: Track AWS API calls
- Terraform Cloud: Built-in audit logs
- Workspace state changes logged automatically

## Hands-on Lab: Implement Secrets Management

### Step 1: Store Secret in AWS Secrets Manager
```bash
# Create a secret
aws secretsmanager create-secret \
  --name prod/db/password \
  --description "Production database password" \
  --secret-string "SecurePassword123!"

# Retrieve secret
aws secretsmanager get-secret-value \
  --secret-id prod/db/password \
  --query SecretString --output text
```

### Step 2: Reference Secret in Terraform
```hcl
# data.tf
data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = "prod/db/password"
}

locals {
  db_password = jsondecode(data.aws_secretsmanager_secret_version.db_password.secret_string)
}

resource "aws_rds_cluster" "main" {
  master_username = "admin"
  master_password = local.db_password.password
  # password NEVER logged or displayed
}
```

### Step 3: Create Sentinel Policy
```sentinel
# policies/require_encryption.sentinel
import "tfplan/v2" as tfplan

main = rule {
  all tfplan.resource_changes as _, rc {
    rc.type is not "aws_db_instance" or
    (rc.change.after.storage_encrypted is true)
  }
}
```

### Step 4: Enable OPA Policy
```rego
# policies/aws_rds.rego
package terraform

deny[msg] {
  resource := input.resource_changes[_]
  resource.type == "aws_db_instance"
  resource.change.after.storage_encrypted != true
  msg := "RDS instance must have encryption enabled"
}
```

### Step 5: Validate Compliance
```bash
# Check Terraform plan against policies
terraform plan -out=tfplan.json

# Validate with OPA
opa eval -d policies/ -i tfplan.json 'data.terraform.deny'

# Expected output:
# No deny rules triggered = Compliant ✓
```

## Validation
```bash
# Verify secret is stored
aws secretsmanager describe-secret --secret-id prod/db/password

# Check IAM policy allows access
aws iam get-user-policy --user-name terraform-user --policy-name terraform-policy

# Verify CloudTrail logging
aws cloudtrail describe-trails --query 'trailList[0].S3BucketName'

# Check policy evaluation
opa eval -d policies/ -i tfplan.json 'data.terraform'
```

## Cleanup
```bash
# Delete secret
aws secretsmanager delete-secret \
  --secret-id prod/db/password \
  --force-delete-without-recovery

# Remove policies
rm -rf policies/

# Delete CloudTrail
aws cloudtrail delete-trail --name terraform-trail
```

## Common Mistakes
1. **Hardcoded Credentials**: Storing passwords in code or .tfvars files
2. **Over-Privileged IAM**: Giving Terraform full admin access
3. **Missing Encryption**: Not enabling encryption on sensitive resources
4. **No Audit Logging**: Unable to track who changed what
5. **Weak Policy Rules**: Policies that are too permissive
6. **Unrotated Secrets**: Not updating credentials periodically

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Secret not found | Verify secret name, check IAM permissions |
| Policy violations blocking deploys | Review policy rules, adjust if needed |
| Audit logs not appearing | Enable CloudTrail, check S3 bucket |
| Encrypted values in logs | Use sensitive=true in variable outputs |
| OPA evaluation fails | Check Rego syntax, verify input format |

## Next Steps
- Implement organizational policies for all resources
- Set up automated compliance reports
- Configure secret rotation schedules
- Integrate with SIEM for monitoring

# Module 15: Cheatsheet - Real-World Projects

## Project Structure Patterns

### Standard Multi-Environment Layout

```
terraform-project/
├── environments/
│   ├── dev/
│   │   ├── main.tf           # Environment-specific resources
│   │   ├── variables.tf       # Variable definitions
│   │   ├── terraform.tfvars   # Variable values
│   │   ├── outputs.tf         # Output definitions
│   │   └── backend.tf         # State backend config
│   ├── staging/
│   │   └── (same as dev)
│   └── prod/
│       └── (same as dev)
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── compute/
│   ├── database/
│   └── (other modules)
├── policies/
│   ├── compliance.sentinel
│   └── cost-control.sentinel
├── docs/
│   ├── architecture.md
│   ├── runbook.md
│   └── disaster-recovery.md
├── scripts/
│   ├── promote.sh
│   ├── backup-state.sh
│   └── validate-deployment.sh
└── README.md
```

## Core Commands

### Initialization

| Task | Command |
|------|---------|
| Initialize new environment | `cd environments/dev && terraform init` |
| Initialize with backend config | `terraform init -backend-config="key=value"` |
| Upgrade providers | `terraform init -upgrade` |
| Unset backend | `terraform init -backend=false` |
| Force backend migration | `terraform init -migrate-state` |

### Planning & Deployment

| Task | Command |
|------|---------|
| Plan single environment | `cd environments/dev && terraform plan` |
| Plan all environments | `for env in dev staging prod; do terraform -chdir=environments/$env plan; done` |
| Save plan file | `terraform plan -out=plan.tfplan` |
| Inspect saved plan | `terraform show plan.tfplan` |
| Plan in JSON | `terraform plan -json > plan.json` |
| Apply plan | `terraform apply plan.tfplan` |
| Destroy environment | `terraform destroy -auto-approve` |

### Module Management

| Task | Command |
|------|---------|
| Initialize modules | `terraform init` |
| Get module sources | `terraform get` |
| Update modules | `terraform get -update` |
| List modules | `terraform graph \| grep module` |
| View module outputs | `terraform console` then `module.vpc.vpc_id` |

### State Management

| Task | Command |
|------|---------|
| List all resources | `terraform state list` |
| Show resource details | `terraform state show module.vpc.aws_vpc.main` |
| Move resource | `terraform state mv aws_s3_bucket.old aws_s3_bucket.new` |
| Remove resource | `terraform state rm aws_instance.old` |
| Backup state | `terraform state pull > state-backup.json` |
| Restore state | `terraform state push state-backup.json` |
| Pull remote state | `terraform state pull` |
| Push local state | `terraform state push` |

### Validation & Formatting

| Task | Command |
|------|---------|
| Validate syntax | `terraform validate` |
| Format files | `terraform fmt -recursive .` |
| Format with checks | `terraform fmt -check -recursive .` |
| Check style | `tflint --init && tflint` |
| Run tests | `terraform test` |

## Module Development

### Basic Module Structure

```hcl
# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = var.enable_dns
  
  tags = {
    Name = var.vpc_name
  }
}

# modules/vpc/variables.tf
variable "vpc_name" {
  type        = string
  description = "Name of VPC"
}

variable "vpc_cidr" {
  type        = string
  description = "CIDR block"
  validation {
    condition     = can(cidrhost(var.vpc_cidr, 0))
    error_message = "Invalid CIDR block"
  }
}

# modules/vpc/outputs.tf
output "vpc_id" {
  value       = aws_vpc.main.id
  description = "VPC ID"
}
```

### Module Usage Patterns

| Pattern | Code |
|---------|------|
| Local module | `source = "../../modules/vpc"` |
| Registry module | `source = "terraform-aws-modules/vpc/aws"` |
| Git module | `source = "git::https://github.com/user/repo.git//modules/vpc"` |
| With version | `source = "terraform-aws-modules/vpc/aws" version = "~> 5.0"` |
| Pass variables | `vpc_cidr = var.vpc_cidr` |
| Pass locals | `tags = local.common_tags` |

## Environment Configuration

### Variable File Pattern

```hcl
# environments/dev/terraform.tfvars
aws_region    = "us-east-1"
environment   = "dev"
vpc_cidr      = "10.0.0.0/16"
instance_type = "t3.micro"
instance_count = 1

# Promotion flow
# dev → staging → prod
```

### Backend Configuration

```hcl
# environments/dev/backend.tf
terraform {
  backend "s3" {
    bucket         = "terraform-state-myorg"
    key            = "dev/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

### Provider Configuration

```hcl
# environments/dev/main.tf
provider "aws" {
  region = var.aws_region
  
  assume_role {
    role_arn = "arn:aws:iam::ACCOUNT:role/TerraformRole"
  }
}
```

## Team Collaboration

### State Locking Setup

```bash
# Create DynamoDB table
aws dynamodb create-table \
  --table-name terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5

# Create S3 bucket
aws s3 mb s3://terraform-state-$(date +%s)

# Enable versioning
aws s3api put-bucket-versioning \
  --bucket bucket-name \
  --versioning-configuration Status=Enabled

# Enable encryption
aws s3api put-bucket-encryption \
  --bucket bucket-name \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'
```

### Access Control

| Control | Implementation |
|---------|-----------------|
| Restrict S3 state bucket | Deny all except role ARN |
| Limit DynamoDB access | Only TerraformRole can write |
| Require MFA for prod | Add MFA requirement to IAM |
| Audit trail | Enable CloudTrail on S3 bucket |
| State encryption | Enable S3 encryption + KMS |

## Cost Management

### Cost Tracking Tags

```hcl
locals {
  common_tags = {
    Environment = var.environment
    Project     = var.project_name
    CostCenter  = var.cost_center
    Owner       = var.team_name
    ManagedBy   = "Terraform"
    CreatedAt   = timestamp()
  }
}

resource "aws_instance" "example" {
  # ... configuration ...
  tags = merge(
    local.common_tags,
    {
      Name = "my-instance"
    }
  )
}
```

### Cost Monitoring Commands

| Task | Command |
|------|---------|
| Get monthly costs | `aws ce get-cost-and-usage --time-period Start=2024-01-01,End=2024-02-01 --granularity MONTHLY --metrics UnblendedCost --filter '{"Tags":{"Key":"Environment"}}'` |
| Set budget alert | `aws budgets create-budget --account-id ACCOUNT_ID --budget file://budget.json` |
| Check anomalies | `aws ce get-anomaly-monitor --monitor-arn arn` |
| List expensive resources | `aws ce get-cost-and-usage --group-by Type=RESOURCE --metrics UnblendedCost` |

## Compliance & Policies

### Sentinel Policy Example

```python
# Enforce mandatory tags
mandatory_tags = ["Environment", "Project", "Owner"]

main = rule {
  all resources as type, resources {
    all resources as name, attributes {
      attributes.tags is map and
      all mandatory_tags as tag {
        tag in keys(attributes.tags)
      }
    }
  }
}
```

### Policy Validation

| Command | Purpose |
|---------|---------|
| Run sentinel tests | `sentinel test` |
| Check policy syntax | `sentinel apply policies/*.sentinel` |
| Validate Terraform | `terraform validate` |
| Lint checks | `tflint --init && tflint` |

## Disaster Recovery

### Backup Procedures

```bash
# Daily state backup
0 2 * * * terraform state pull > /backups/$(date +\%Y\%m\%d).json

# Cross-region replication
aws s3api put-bucket-replication \
  --bucket terraform-state \
  --replication-configuration '{...}'

# Backup to secondary region
aws s3 sync s3://terraform-state s3://terraform-state-backup

# Verify backup
diff <(terraform state pull) \
     <(aws s3 cp s3://terraform-state-backup/terraform.tfstate -)
```

### Recovery Steps

```bash
# 1. Assess damage
terraform state list
terraform state show resource_name

# 2. Restore from backup
aws s3 cp s3://terraform-state-backup/terraform.tfstate .

# 3. Migrate state
terraform state push terraform.tfstate

# 4. Verify recovery
terraform plan
# Should show no changes

# 5. Update documentation
echo "Recovery completed at $(date)" >> disaster-recovery.log
```

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Terraform Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: 1.5.0
      
      - name: Validate
        run: terraform validate
      
      - name: Plan
        run: terraform plan -out=tfplan
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
      
      - name: Apply
        run: terraform apply tfplan
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

## Promotion Workflow

### Development → Production

```
┌─────────────────────────┐
│   Feature Development   │
│    - Create branch      │
│    - Modify code        │
│    - Commit changes     │
└────────────┬────────────┘
             │
┌────────────▼────────────┐
│   Pull Request Review   │
│    - Code review        │
│    - Approval required  │
│    - Merge to main      │
└────────────┬────────────┘
             │
┌────────────▼────────────┐
│   Dev Deployment        │
│    - Automatic deploy   │
│    - Run tests          │
│    - Validate          │
└────────────┬────────────┘
             │
┌────────────▼────────────┐
│   Staging Deployment    │
│    - Manual trigger     │
│    - Manual approval    │
│    - Run tests         │
└────────────┬────────────┘
             │
┌────────────▼────────────┐
│   Prod Deployment       │
│    - Manual trigger     │
│    - Multiple approval  │
│    - Canary deployment  │
└─────────────────────────┘
```

### Promotion Commands

```bash
# Plan all environments
for env in dev staging prod; do
  echo "=== $env ==="
  terraform -chdir=environments/$env plan
done

# Promote to staging
terraform -chdir=environments/staging apply

# Promote to prod
terraform -chdir=environments/prod apply

# Verify all
for env in dev staging prod; do
  echo "=== $env ==="
  terraform -chdir=environments/$env state list
done
```

## Maintenance & Monitoring

### Regular Tasks

| Frequency | Task |
|-----------|------|
| Daily | Backup state, check for drift |
| Weekly | Review costs, check compliance |
| Monthly | Security audit, version updates |
| Quarterly | Disaster recovery drill |

### Useful Scripts

```bash
# Validate all environments
#!/bin/bash
for env in dev staging prod; do
  echo "Validating $env"
  cd environments/$env
  terraform validate || exit 1
  cd ../..
done

# Check drift
#!/bin/bash
for env in dev staging prod; do
  echo "Checking drift in $env"
  terraform -chdir=environments/$env refresh
  terraform -chdir=environments/$env plan | grep "No changes"
done
```

## Best Practices Summary

| Practice | Benefit |
|----------|---------|
| **One state per environment** | Prevent accidental production changes |
| **Remote state with locking** | Enable team collaboration safely |
| **Module reuse** | Consistent infrastructure, reduce duplication |
| **Environment-specific vars** | Easy promotion through environments |
| **Cost allocation tags** | Track and control spending |
| **Policy as code** | Enforce organizational standards |
| **Version control** | Full audit trail, rollback capability |
| **Automated testing** | Catch issues before deployment |
| **Backup procedures** | Quick disaster recovery |
| **Documentation** | Onboard new team members easily |

---

**Production Checklist:**
- [ ] Remote state configured with encryption
- [ ] State locking enabled via DynamoDB
- [ ] All resources tagged consistently
- [ ] Cost monitoring active
- [ ] Backup procedures automated
- [ ] Disaster recovery plan tested
- [ ] IAM policies least-privilege
- [ ] Compliance policies enforced
- [ ] CI/CD pipeline configured
- [ ] Team access controls in place

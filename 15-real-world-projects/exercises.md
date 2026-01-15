# Module 15: Exercises - Real-World Projects

## Exercise 1: Create Multi-Environment Structure (Easy)
**Objective**: Organize Terraform code for dev/staging/prod environments

Set up a scalable project structure for managing multiple environments.

**Steps**:
1. Create directory structure with environments and modules
2. Create base module for VPC
3. Create terraform.tfvars for each environment
4. Initialize each environment with separate state
5. Verify each environment can be deployed independently

**Expected Output**:
- Directory tree showing:
  ```
  terraform-project/
  ├── environments/
  │   ├── dev/
  │   │   ├── main.tf
  │   │   ├── variables.tf
  │   │   ├── terraform.tfvars
  │   │   └── .terraform/
  │   ├── staging/
  │   └── prod/
  └── modules/
      └── vpc/
  ```

**Validation**:
```bash
# Each environment should have terraform initialized
ls environments/*/
# Shows: main.tf, terraform.tfstate, .terraform

# Each has separate state file
terraform -chdir=environments/dev state list
terraform -chdir=environments/prod state list
# Different resources listed
```

---

## Exercise 2: Build Reusable VPC Module (Easy)
**Objective**: Create parameterized VPC module for reuse across environments

Develop a module that can be used with different configurations.

**Steps**:
1. Create modules/vpc/main.tf with VPC resource
2. Create modules/vpc/variables.tf with input variables
3. Create modules/vpc/outputs.tf with VPC ID and CIDR
4. Use module from dev environment
5. Parameterize: vpc_cidr, name, region, enable_dns

**Expected Output**:
- VPC module accepts parameters
- Returns VPC ID and subnet IDs
- Can be used multiple times with different configs

**Module Usage**:
```hcl
module "vpc" {
  source = "../../modules/vpc"
  
  vpc_cidr    = var.vpc_cidr
  vpc_name    = var.environment
  enable_dns  = true
  
  tags = {
    Environment = var.environment
  }
}
```

**Validation**:
```bash
# Module creates resources
terraform apply
aws ec2 describe-vpcs --filters Name=tag:Environment,Values=dev

# Can be reused
# Update staging/main.tf to use same module
terraform -chdir=environments/staging apply
aws ec2 describe-vpcs --filters Name=tag:Environment,Values=staging
```

---

## Exercise 3: Implement Environment-Specific Variables (Easy)
**Objective**: Use terraform.tfvars to customize each environment

Create configuration that differs per environment without code changes.

**Steps**:
1. Create environments/dev/terraform.tfvars
2. Create environments/prod/terraform.tfvars with different values
3. Use variables for: instance type, count, image ID
4. Verify dev uses t3.micro, prod uses t3.large
5. Document all variable meanings

**Dev Configuration**:
```hcl
# environments/dev/terraform.tfvars
environment    = "dev"
vpc_cidr       = "10.0.0.0/16"
instance_type  = "t3.micro"
instance_count = 1
enable_monitoring = false
```

**Prod Configuration**:
```hcl
# environments/prod/terraform.tfvars
environment    = "prod"
vpc_cidr       = "10.1.0.0/16"
instance_type  = "t3.large"
instance_count = 3
enable_monitoring = true
```

**Validation**:
```bash
# Dev shows t3.micro
terraform -chdir=environments/dev plan | grep t3.micro

# Prod shows t3.large
terraform -chdir=environments/prod plan | grep t3.large

# Instance counts differ
terraform -chdir=environments/dev plan | grep "count = 1"
terraform -chdir=environments/prod plan | grep "count = 3"
```

---

## Exercise 4: Set Up Local Module Composition (Easy)
**Objective**: Combine multiple modules in a single environment

Create dependencies between modules within an environment.

**Steps**:
1. Create modules/compute and modules/database
2. VPC module outputs VPC ID
3. Compute module uses VPC ID from VPC module
4. Database module uses VPC ID from VPC module
5. Set up proper module call order in main.tf

**Main Configuration**:
```hcl
module "vpc" {
  source = "../../modules/vpc"
  vpc_cidr = var.vpc_cidr
}

module "compute" {
  source  = "../../modules/compute"
  vpc_id  = module.vpc.vpc_id
  instance_type = var.instance_type
}

module "database" {
  source = "../../modules/database"
  vpc_id = module.vpc.vpc_id
}
```

**Validation**:
```bash
# All modules referenced correctly
terraform validate
# Output: Success! The configuration is valid.

# Dependency order respected
terraform plan | grep "module\." | head
# Shows vpc created before compute/database
```

---

## Exercise 5: Implement Team State Management (Medium)
**Objective**: Set up shared state with proper access controls

Configure S3 backend with DynamoDB locks for team collaboration.

**Steps**:
1. Create backend.tf with S3 backend configuration
2. Create DynamoDB table for state locking
3. Enable versioning on S3 bucket
4. Configure bucket encryption
5. Initialize with remote state
6. Test that team members see shared state

**Backend Configuration**:
```hcl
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

**Validation**:
```bash
# State is remote
terraform state list
# Should show resources from S3, not local

# Locking works
terraform apply &
# In another terminal
terraform plan
# Should see "Acquiring state lock"

# Check S3
aws s3 ls s3://terraform-state-myorg/
```

---

## Exercise 6: Create Promotion Pipeline (Medium)
**Objective**: Design deployment flow from dev through production

Establish controlled progression across environments.

**Steps**:
1. Create promotion workflow using tags
2. Tag resources with environment
3. Create validation checks before promotion
4. Document promotion process
5. Implement approval process between envs

**Promotion Process**:
```
Dev (auto-deploy)
  ↓ (manual approval)
Staging (manual deploy)
  ↓ (manual approval)
Prod (manual deploy)
```

**Validation Tags**:
```hcl
tags = {
  Environment = var.environment
  Project     = "myapp"
  ManagedBy   = "terraform"
  CostCenter  = "engineering"
}
```

**Validation**:
```bash
# Verify tags on dev resources
aws ec2 describe-instances --filters Name=tag:Environment,Values=dev \
  | jq '.Reservations[].Instances[].Tags'

# Promote to staging only after validation
terraform -chdir=environments/staging plan
# Review changes before apply
terraform -chdir=environments/staging apply

# Same for prod
terraform -chdir=environments/prod plan
terraform -chdir=environments/prod apply
```

---

## Exercise 7: Implement Cost Tracking (Medium)
**Objective**: Monitor infrastructure costs per environment

Set up mechanisms to track and control costs.

**Steps**:
1. Add cost allocation tags to all resources
2. Create AWS Cost Explorer queries
3. Set budget alerts per environment
4. Document cost optimization opportunities
5. Create monthly cost report structure

**Cost Allocation Tags**:
```hcl
tags = {
  Environment = var.environment
  CostCenter  = var.cost_center
  Project     = var.project_name
  Owner       = var.team_name
}
```

**AWS Budget Alert**:
```bash
# Create budget for dev environment
aws budgets create-budget \
  --account-id $(aws sts get-caller-identity --query Account -o text) \
  --budget file://budget-dev.json

# Monitor cost anomalies
aws ce list-cost-allocation-tags --status Inactive
```

**Validation**:
```bash
# View costs by environment
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity DAILY \
  --metrics UnblendedCost \
  --filter Tags

# Check for high-cost resources
aws ec2 describe-instances --filters Name=tag:Environment,Values=prod \
  | jq '.Reservations[].Instances[] | {InstanceType, State}'
```

---

## Exercise 8: Build Disaster Recovery Plan (Medium)
**Objective**: Create backup and recovery procedures

Implement infrastructure backup and recovery mechanisms.

**Steps**:
1. Create cross-region backup resources
2. Set up automated backup schedules
3. Document recovery procedures
4. Create backup validation tests
5. Test disaster recovery scenario

**Backup Configuration**:
```hcl
# Enable S3 cross-region replication
resource "aws_s3_bucket_replication_configuration" "backup" {
  bucket = aws_s3_bucket.main.id
  
  rule {
    status = "Enabled"
    destination {
      bucket = aws_s3_bucket.backup.arn
      replication_time {
        status = "Enabled"
        time {
          minutes = 15
        }
      }
    }
  }
}
```

**Recovery Procedure**:
```bash
# 1. Identify failure
# 2. Verify backup availability
aws s3 sync s3://terraform-state-backup /tmp/recovery

# 3. Create new infrastructure
terraform -chdir=environments/prod init \
  -backend-config="bucket=terraform-state-backup"

# 4. Verify all resources
terraform state list
terraform state show

# 5. Run validation
terraform plan
```

**Validation**:
```bash
# Backups created regularly
aws s3 ls s3://terraform-state-backup/ --recursive

# Replication enabled
aws s3api get-bucket-replication \
  --bucket terraform-state-myorg

# Recovery test passes
terraform -chdir=environments/prod plan
# Should show no changes after recovery
```

---

## Exercise 9: Enforce Compliance Policies (Medium)
**Objective**: Implement policy-as-code for compliance

Use Terraform policies to enforce organizational standards.

**Steps**:
1. Create Sentinel policies for resource compliance
2. Implement encryption requirements
3. Enforce tagging standards
4. Create policy as code rules
5. Test policy violations are caught

**Sentinel Policy Example**:
```python
# Allow only approved instance types
allowed_types = ["t3.micro", "t3.small", "t3.medium", "t3.large"]

main = rule {
  all aws_instance.* as inst {
    inst.instance_type in allowed_types
  }
}
```

**Apply Policy**:
```bash
# Create sentinel policy file
mkdir -p policies
cat > policies/allowed-instance-types.sentinel << 'EOF'
# Sentinel code here
EOF

# Test policy
sentinel test policies/allowed-instance-types.sentinel
```

**Validation**:
```bash
# Attempting to use non-approved instance violates policy
# Update dev/terraform.tfvars with t3.xlarge
terraform plan
# Output: Sentinel policy check failed

# Fix to approved type
terraform plan
# Output: Plan succeeded
```

---

## Exercise 10: Complete Multi-Environment Project (Medium)
**Objective**: Build complete production-ready multi-environment setup

Integrate all previous exercises into cohesive project.

**Requirements**:
- Three environments: dev, staging, prod
- Shared modules: vpc, compute, database
- Remote state with locking
- Environment-specific configurations
- Cost tracking and monitoring
- Disaster recovery plan
- Compliance policies
- Deployment promotion process

**Project Structure**:
```
my-infrastructure/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── backend.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   └── prod/
├── modules/
│   ├── vpc/
│   ├── compute/
│   └── database/
├── policies/
│   └── compliance.sentinel
└── README.md
```

**Deployment Steps**:
1. Initialize all environments with shared modules
2. Deploy to dev (automatic)
3. Validate dev deployment
4. Promote to staging (manual)
5. Run compliance checks
6. Promote to prod (manual with approval)
7. Verify all environments
8. Set up backup and recovery
9. Configure cost monitoring

**Validation**:
```bash
# All environments deployed
for env in dev staging prod; do
  echo "Environment: $env"
  terraform -chdir=environments/$env state list
done

# Resources properly tagged
aws ec2 describe-instances --query 'Reservations[].Instances[].Tags' \
  | jq '.[] | map(select(.Key=="Environment")) | .[0]'

# State is remote for all
file environments/*/terraform.tfstate
# Should show terraform.tfstate is ASCII (not local state)

# Promotion process documented
cat README.md | grep -A 10 "Promotion"

# Compliance policies active
sentinel test policies/*.sentinel

# Disaster recovery plan in place
ls -la docs/disaster-recovery.md
```

---

## Summary

These exercises build a complete multi-environment Terraform project:

1. **Exercises 1-4**: Foundation (structure, modules, variables, composition)
2. **Exercises 5-7**: Team collaboration (state, promotion, cost tracking)
3. **Exercises 8-9**: Production readiness (disaster recovery, compliance)
4. **Exercise 10**: Integration of all skills

Complete these exercises to master real-world Terraform patterns used in enterprise environments.

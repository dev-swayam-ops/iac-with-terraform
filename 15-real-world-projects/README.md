# Module 15: Real-World Projects

## What You'll Learn
- **Multi-Environment Setup**: Organizing code for dev/staging/production
- **Reusable Patterns**: Best practices for real-world infrastructure
- **Team Collaboration**: Working with teams on shared infrastructure
- **Enterprise Patterns**: Scalable infrastructure-as-code practices
- **Disaster Recovery**: Planning for infrastructure failures
- **Cost Optimization**: Reducing infrastructure costs in practice
- **Compliance**: Implementing compliance requirements
- **Case Studies**: Real examples and lessons learned

## Prerequisites
- Completed modules 00-13 (full Terraform expertise)
- Experience with cloud infrastructure
- Understanding of DevOps practices
- Team collaboration experience
- Terraform v1.5.0+

## Key Concepts

### Multi-Environment Setup
- Separate state files per environment
- Environment-specific variables and modules
- Promotion pipeline: dev → staging → production
- Consistent infrastructure definitions

### Reusable Patterns
- Modular design for code reuse
- Shared modules across projects
- Configuration inheritance
- DRY (Don't Repeat Yourself) principle

### Team Collaboration
- Code review workflows
- Shared state management
- Permission controls
- Change approval processes

### Enterprise Patterns
- Centralized policy enforcement
- Audit logging and compliance
- Cost tracking and allocation
- Disaster recovery planning

## Hands-on Lab: Multi-Environment Project

### Step 1: Create Project Structure
```bash
mkdir -p terraform-project/{environments/{dev,staging,prod},modules/{vpc,compute,database}}

cd terraform-project

# Create shared module
mkdir -p modules/vpc
cat > modules/vpc/main.tf << 'EOF'
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  
  tags = {
    Name        = var.vpc_name
    Environment = var.environment
  }
}
EOF
```

### Step 2: Create Environment Configuration
```hcl
# environments/dev/terraform.tfvars
aws_region  = "us-east-1"
environment = "dev"
vpc_cidr    = "10.0.0.0/16"
instance_type = "t3.micro"
instance_count = 1

# environments/prod/terraform.tfvars
aws_region  = "us-east-1"
environment = "prod"
vpc_cidr    = "10.1.0.0/16"
instance_type = "t3.large"
instance_count = 3
```

### Step 3: Create Main Configuration
```hcl
# environments/dev/main.tf
module "vpc" {
  source = "../../modules/vpc"
  
  vpc_name    = "${var.environment}-vpc"
  vpc_cidr    = var.vpc_cidr
  environment = var.environment
}

module "compute" {
  source = "../../modules/compute"
  
  vpc_id         = module.vpc.vpc_id
  instance_type  = var.instance_type
  instance_count = var.instance_count
  environment    = var.environment
}
```

### Step 4: Initialize Environments
```bash
# Initialize dev environment
cd environments/dev
terraform init
terraform plan

# Initialize prod environment (separate state)
cd ../prod
terraform init
terraform plan
```

### Step 5: Deploy and Validate
```bash
# Deploy dev
cd ../dev
terraform apply -auto-approve

# Verify
terraform output
aws ec2 describe-instances --filters Name=tag:Environment,Values=dev
```

## Validation
```bash
# Both environments have separate states
ls terraform.tfstate*
# Shows: dev/terraform.tfstate, prod/terraform.tfstate

# Resources are isolated
aws ec2 describe-vpcs --filters Name=cidr,Values=10.0.0.0/16
aws ec2 describe-vpcs --filters Name=cidr,Values=10.1.0.0/16

# Module reuse verified
grep -r "source = " environments/*/main.tf
# Shows both use same modules
```

## Cleanup
```bash
# Destroy environments
cd environments/dev
terraform destroy

cd ../prod
terraform destroy

# Remove project structure
cd ../.. && rm -rf terraform-project
```

## Common Mistakes
1. **Single State File**: Storing all environments in one state
2. **Hardcoded Values**: Values not parameterized for reuse
3. **Code Duplication**: Copying code instead of using modules
4. **No Version Control**: Infrastructure code not in Git
5. **Manual Changes**: Editing infrastructure outside Terraform
6. **Inadequate Testing**: No validation before production

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| State conflicts | Multiple people editing same env | Use remote state with locking |
| Environment drift | Manual changes in prod | Enable state validation, restrict access |
| Module versioning | Incompatible module versions | Pin module versions explicitly |
| Cost surprises | No cost visibility | Implement Infracost, set budgets |
| Compliance failures | Policies not enforced | Enable policy as code (Sentinel/OPA) |

## Next Steps
- Implement complete multi-environment project
- Set up CI/CD pipeline for deployments
- Create disaster recovery procedures
- Establish team standards and guidelines

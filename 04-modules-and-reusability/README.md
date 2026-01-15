# 04 - Modules and Reusability

## What You'll Learn
- Module structure and organization
- Creating reusable module components
- Module inputs (variables) and outputs
- Using modules from registry (public and private)
- Module versioning and source options
- Best practices for module design
- Creating a module library

## Prerequisites
- Completed **03-state-and-backends** module
- Understanding of state and backends
- HCL syntax and expressions knowledge
- Terraform workflow (init, plan, apply)

## Key Concepts

### Module
Self-contained package of Terraform configuration reusable across projects.

### Module Root Directory
Directory containing main.tf, variables.tf, outputs.tf for the module.

### Child Module
Module called by another configuration (instantiation of a module).

### Module Registry
Terraform Registry hosting public and private modules (registry.terraform.io).

### Module Source
Path or URL to module: local path, Git repo, Terraform Registry.

### Input Variables
Module parameters allowing customization without code changes.

## Hands-on Lab: Create and Use VPC Module

### Step 1: Create Module Directory Structure
```bash
mkdir -p ~/terraform-learning/04-modules-lab
cd ~/terraform-learning/04-modules-lab

# Create module directory
mkdir -p modules/vpc

# Module structure
# modules/
# └── vpc/
#     ├── main.tf
#     ├── variables.tf
#     └── outputs.tf
```

### Step 2: Create VPC Module
**File: modules/vpc/variables.tf**
```hcl
variable "vpc_name" {
  type        = string
  description = "Name of the VPC"
}

variable "cidr_block" {
  type        = string
  default     = "10.0.0.0/16"
  description = "CIDR block for VPC"
}

variable "enable_dns_hostnames" {
  type        = bool
  default     = true
  description = "Enable DNS hostnames"
}

variable "tags" {
  type        = map(string)
  default     = {}
  description = "Tags for resources"
}
```

**File: modules/vpc/main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

resource "aws_vpc" "main" {
  cidr_block           = var.cidr_block
  enable_dns_hostnames = var.enable_dns_hostnames

  tags = merge(var.tags, {
    Name = var.vpc_name
  })
}

resource "aws_subnet" "main" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.cidr_block, 2, 0)
  map_public_ip_on_launch = true

  tags = merge(var.tags, {
    Name = "${var.vpc_name}-subnet"
  })
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = merge(var.tags, {
    Name = "${var.vpc_name}-igw"
  })
}
```

**File: modules/vpc/outputs.tf**
```hcl
output "vpc_id" {
  value       = aws_vpc.main.id
  description = "VPC ID"
}

output "subnet_id" {
  value       = aws_subnet.main.id
  description = "Subnet ID"
}

output "igw_id" {
  value       = aws_internet_gateway.main.id
  description = "Internet Gateway ID"
}
```

### Step 3: Create Root Configuration
**File: main.tf**
```hcl
terraform {
  required_version = ">= 1.0"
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

module "vpc_prod" {
  source = "./modules/vpc"

  vpc_name = "production"
  cidr_block = "10.0.0.0/16"
  
  tags = {
    Environment = "Production"
  }
}

module "vpc_dev" {
  source = "./modules/vpc"

  vpc_name = "development"
  cidr_block = "10.1.0.0/16"
  
  tags = {
    Environment = "Development"
  }
}
```

**File: outputs.tf**
```hcl
output "prod_vpc_id" {
  value = module.vpc_prod.vpc_id
}

output "dev_vpc_id" {
  value = module.vpc_dev.vpc_id
}
```

### Step 4: Initialize and Deploy
```bash
terraform init
terraform plan
terraform apply -auto-approve
```

**Expected Output:**
```
module.vpc_prod.aws_vpc.main: Creating...
module.vpc_dev.aws_vpc.main: Creating...
...
Outputs:
prod_vpc_id = "vpc-1234567890abcdef0"
dev_vpc_id = "vpc-0fedcba9876543210"
```

## Validation
✅ Module directory structure created
✅ Module variables defined and validated
✅ Module outputs exported correctly
✅ Root configuration calls modules
✅ Multiple module instances created
✅ terraform.tfstate shows module resources
✅ Outputs display VPC IDs

## Cleanup
```bash
terraform destroy -auto-approve
rm -rf .terraform/ modules/
```

## Common Mistakes
1. **Missing provider in module** - Add terraform block with required_providers
2. **Not exporting outputs** - Root needs module.name.output_name syntax
3. **Hardcoding values** - Use variables for flexibility
4. **Deep nesting** - Keep modules 2-3 levels deep
5. **Complex dependencies** - Use depends_on if needed

## Troubleshooting
| Issue | Solution |
|-------|----------|
| `Module not found` | Verify path in source argument |
| `Variable validation failed` | Check variable types match module definition |
| `Output undefined` | Verify output defined in module outputs.tf |
| `Provider conflict` | Ensure provider config in module root |

## Next Steps
→ Move to **05-terraform-aws-labs** for practical AWS provisioning!

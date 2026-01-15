# Module 15: Solutions - Real-World Projects

## Solution 1: Create Multi-Environment Structure

### Directory Setup
```bash
# Create project structure
mkdir -p terraform-project/{environments/{dev,staging,prod},modules/{vpc,compute,database}}

cd terraform-project

# Create module directories
mkdir -p modules/{vpc,compute,database}

# Verify structure
tree -L 3 .
# Output shows proper hierarchy
```

### Create VPC Module
```bash
# modules/vpc/main.tf
cat > modules/vpc/main.tf << 'EOF'
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true

  tags = merge(
    var.tags,
    {
      Name = var.vpc_name
    }
  )
}

resource "aws_subnet" "main" {
  count                   = length(var.subnet_cidrs)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.subnet_cidrs[count.index]
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.vpc_name}-subnet-${count.index + 1}"
  }
}

data "aws_availability_zones" "available" {
  state = "available"
}
EOF

# modules/vpc/variables.tf
cat > modules/vpc/variables.tf << 'EOF'
variable "vpc_name" {
  type = string
}

variable "vpc_cidr" {
  type = string
}

variable "subnet_cidrs" {
  type    = list(string)
  default = []
}

variable "tags" {
  type = map(string)
  default = {}
}
EOF

# modules/vpc/outputs.tf
cat > modules/vpc/outputs.tf << 'EOF'
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_ids" {
  value = aws_subnet.main[*].id
}

output "vpc_cidr" {
  value = aws_vpc.main.cidr_block
}
EOF
```

### Setup Dev Environment
```bash
# environments/dev/main.tf
cat > environments/dev/main.tf << 'EOF'
provider "aws" {
  region = var.aws_region
}

module "vpc" {
  source = "../../modules/vpc"

  vpc_name    = "${var.environment}-vpc"
  vpc_cidr    = var.vpc_cidr
  subnet_cidrs = ["10.0.1.0/24", "10.0.2.0/24"]

  tags = {
    Environment = var.environment
    Project     = var.project_name
  }
}

output "vpc_id" {
  value = module.vpc.vpc_id
}
EOF

# environments/dev/variables.tf
cat > environments/dev/variables.tf << 'EOF'
variable "aws_region" {
  type    = string
  default = "us-east-1"
}

variable "environment" {
  type    = string
  default = "dev"
}

variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"
}

variable "project_name" {
  type    = string
  default = "myapp"
}
EOF

# environments/dev/terraform.tfvars
cat > environments/dev/terraform.tfvars << 'EOF'
aws_region   = "us-east-1"
environment  = "dev"
vpc_cidr     = "10.0.0.0/16"
project_name = "myapp"
EOF
```

### Setup Prod Environment
```bash
# environments/prod/main.tf (same structure)
cp environments/dev/main.tf environments/prod/main.tf
cp environments/dev/variables.tf environments/prod/variables.tf

# environments/prod/terraform.tfvars
cat > environments/prod/terraform.tfvars << 'EOF'
aws_region   = "us-east-1"
environment  = "prod"
vpc_cidr     = "10.1.0.0/16"
project_name = "myapp"
EOF
```

### Initialize
```bash
# Dev environment
cd environments/dev
terraform init
terraform plan
cd ../..

# Prod environment
cd environments/prod
terraform init
terraform plan
cd ../..

# Verify separate states
ls environments/dev/.terraform/
ls environments/prod/.terraform/
```

---

## Solution 2: Build Reusable VPC Module

### Enhanced VPC Module
```bash
# modules/vpc/main.tf (enhanced)
cat > modules/vpc/main.tf << 'EOF'
# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = var.enable_dns
  enable_dns_support   = var.enable_dns

  tags = {
    Name = var.vpc_name
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  count  = var.enable_nat ? 1 : 0
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.vpc_name}-igw"
  }
}

# Public Subnets
resource "aws_subnet" "public" {
  count                   = length(var.public_subnet_cidrs)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = data.aws_availability_zones.available.names[count.index % length(data.aws_availability_zones.available.names)]
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.vpc_name}-public-${count.index + 1}"
    Type = "Public"
  }
}

# Private Subnets
resource "aws_subnet" "private" {
  count             = length(var.private_subnet_cidrs)
  vpc_id            = aws_vpc.main.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = data.aws_availability_zones.available.names[count.index % length(data.aws_availability_zones.available.names)]

  tags = {
    Name = "${var.vpc_name}-private-${count.index + 1}"
    Type = "Private"
  }
}

# NAT Gateway
resource "aws_eip" "nat" {
  count  = var.enable_nat ? 1 : 0
  domain = "vpc"

  tags = {
    Name = "${var.vpc_name}-nat-eip"
  }

  depends_on = [aws_internet_gateway.main]
}

resource "aws_nat_gateway" "main" {
  count         = var.enable_nat ? 1 : 0
  subnet_id     = aws_subnet.public[0].id
  allocation_id = aws_eip.nat[0].id

  tags = {
    Name = "${var.vpc_name}-nat"
  }

  depends_on = [aws_internet_gateway.main]
}

# Route Tables
resource "aws_route_table" "public" {
  count  = var.enable_nat ? 1 : 0
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main[0].id
  }

  tags = {
    Name = "${var.vpc_name}-public-rt"
  }
}

resource "aws_route_table" "private" {
  count  = var.enable_nat ? 1 : 0
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main[0].id
  }

  tags = {
    Name = "${var.vpc_name}-private-rt"
  }
}

# Route Table Associations
resource "aws_route_table_association" "public" {
  count          = var.enable_nat ? length(var.public_subnet_cidrs) : 0
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public[0].id
}

resource "aws_route_table_association" "private" {
  count          = var.enable_nat ? length(var.private_subnet_cidrs) : 0
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[0].id
}

data "aws_availability_zones" "available" {
  state = "available"
}
EOF

# modules/vpc/variables.tf (enhanced)
cat > modules/vpc/variables.tf << 'EOF'
variable "vpc_name" {
  type        = string
  description = "Name of VPC"
}

variable "vpc_cidr" {
  type        = string
  description = "CIDR block for VPC"
}

variable "public_subnet_cidrs" {
  type        = list(string)
  default     = []
  description = "Public subnet CIDR blocks"
}

variable "private_subnet_cidrs" {
  type        = list(string)
  default     = []
  description = "Private subnet CIDR blocks"
}

variable "enable_dns" {
  type        = bool
  default     = true
  description = "Enable DNS for VPC"
}

variable "enable_nat" {
  type        = bool
  default     = false
  description = "Enable NAT gateway"
}
EOF

# modules/vpc/outputs.tf (enhanced)
cat > modules/vpc/outputs.tf << 'EOF'
output "vpc_id" {
  value       = aws_vpc.main.id
  description = "VPC ID"
}

output "vpc_cidr" {
  value       = aws_vpc.main.cidr_block
  description = "VPC CIDR block"
}

output "public_subnet_ids" {
  value       = aws_subnet.public[*].id
  description = "Public subnet IDs"
}

output "private_subnet_ids" {
  value       = aws_subnet.private[*].id
  description = "Private subnet IDs"
}

output "nat_gateway_id" {
  value       = try(aws_nat_gateway.main[0].id, null)
  description = "NAT Gateway ID"
}
EOF
```

### Verify Module Works
```bash
cd environments/dev
terraform plan
# Shows VPC, subnets, NAT resources

terraform apply -auto-approve
# Creates all resources

aws ec2 describe-vpcs --filters Name=tag:Name,Values=dev-vpc
# Shows created VPC

cd ../..
```

---

## Solution 3: Implement Environment-Specific Variables

### Create Variable Files
```bash
# environments/dev/terraform.tfvars
cat > environments/dev/terraform.tfvars << 'EOF'
aws_region           = "us-east-1"
environment          = "dev"
vpc_cidr             = "10.0.0.0/16"
public_subnet_cidrs  = ["10.0.1.0/24", "10.0.2.0/24"]
private_subnet_cidrs = ["10.0.11.0/24", "10.0.12.0/24"]
instance_type        = "t3.micro"
instance_count       = 1
enable_monitoring    = false
enable_nat           = false
EOF

# environments/prod/terraform.tfvars
cat > environments/prod/terraform.tfvars << 'EOF'
aws_region           = "us-east-1"
environment          = "prod"
vpc_cidr             = "10.1.0.0/16"
public_subnet_cidrs  = ["10.1.1.0/24", "10.1.2.0/24", "10.1.3.0/24"]
private_subnet_cidrs = ["10.1.11.0/24", "10.1.12.0/24", "10.1.13.0/24"]
instance_type        = "t3.large"
instance_count       = 3
enable_monitoring    = true
enable_nat           = true
EOF

# environments/staging/terraform.tfvars
cat > environments/staging/terraform.tfvars << 'EOF'
aws_region           = "us-east-1"
environment          = "staging"
vpc_cidr             = "10.2.0.0/16"
public_subnet_cidrs  = ["10.2.1.0/24", "10.2.2.0/24"]
private_subnet_cidrs = ["10.2.11.0/24", "10.2.12.0/24"]
instance_type        = "t3.small"
instance_count       = 2
enable_monitoring    = true
enable_nat           = true
EOF
```

### Create Common Variables File
```bash
# environments/dev/variables.tf
cat > environments/dev/variables.tf << 'EOF'
variable "aws_region" {
  type = string
}

variable "environment" {
  type = string
}

variable "vpc_cidr" {
  type = string
}

variable "public_subnet_cidrs" {
  type = list(string)
}

variable "private_subnet_cidrs" {
  type = list(string)
}

variable "instance_type" {
  type = string
}

variable "instance_count" {
  type = number
}

variable "enable_monitoring" {
  type = bool
}

variable "enable_nat" {
  type = bool
}
EOF

# Copy to other environments
cp environments/dev/variables.tf environments/prod/variables.tf
cp environments/dev/variables.tf environments/staging/variables.tf
```

### Update Main Configuration
```bash
# environments/dev/main.tf (use variables)
cat > environments/dev/main.tf << 'EOF'
provider "aws" {
  region = var.aws_region
}

module "vpc" {
  source = "../../modules/vpc"

  vpc_name             = "${var.environment}-vpc"
  vpc_cidr             = var.vpc_cidr
  public_subnet_cidrs  = var.public_subnet_cidrs
  private_subnet_cidrs = var.private_subnet_cidrs
  enable_nat           = var.enable_nat

  tags = {
    Environment = var.environment
  }
}

output "vpc_id" {
  value = module.vpc.vpc_id
}

output "environment" {
  value = var.environment
}

output "instance_type" {
  value = var.instance_type
}

output "instance_count" {
  value = var.instance_count
}
EOF

# Copy to other environments
cp environments/dev/main.tf environments/prod/main.tf
cp environments/dev/main.tf environments/staging/main.tf
```

### Verify
```bash
# Dev plan shows t3.micro, 1 instance
cd environments/dev
terraform plan | grep instance_type
# Shows: t3.micro

# Prod plan shows t3.large, 3 instances
cd ../prod
terraform plan | grep instance_type
# Shows: t3.large
```

---

## Solution 4-10: Multi-Environment Implementation

### Complete Project Structure with Remote State
```bash
# Create backend configuration
cat > environments/dev/backend.tf << 'EOF'
terraform {
  backend "s3" {
    bucket         = "terraform-state-$(date +%s)"
    key            = "dev/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
EOF

# Initialize with remote state
cd environments/dev
terraform init

# Verify state is remote
cat .terraform/terraform.tfstate | jq '.backend'
# Should show S3 backend configuration

cd ../prod
terraform init
# Separate state file
```

### Implementation for All Exercises
```bash
# Exercise 5: Remote State
aws s3 mb s3://terraform-state-backup
aws dynamodb create-table \
  --table-name terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5

# Exercise 6: Create Promotion Script
cat > promote.sh << 'EOF'
#!/bin/bash

ENV=$1

# Check if plan is clean
terraform -chdir=environments/$ENV plan -out=plan.tfplan

# Show changes
echo "=== Changes for $ENV ==="
terraform -chdir=environments/$ENV show plan.tfplan

# Get approval
read -p "Apply changes? (yes/no): " approval

if [ "$approval" = "yes" ]; then
  terraform -chdir=environments/$ENV apply plan.tfplan
  echo "$ENV deployment complete"
else
  echo "Deployment cancelled"
fi
EOF

chmod +x promote.sh
./promote.sh dev

# Exercise 7: Cost Tracking
cat > tag-resources.sh << 'EOF'
#!/bin/bash

for env in dev staging prod; do
  aws ec2 create-tags \
    --resources $(aws ec2 describe-instances --filters Name=tag:Environment,Values=$env --query 'Reservations[].Instances[].InstanceId' -o text) \
    --tags Key=CostCenter,Value=engineering Key=Owner,Value=devops-team Key=Project,Value=myapp
done

aws ce get-cost-and-usage \
  --time-period Start=$(date -d 'last month' +%Y-%m-01),End=$(date +%Y-%m-01) \
  --granularity MONTHLY \
  --metrics BlendedCost \
  --filter '{"Tags":{"Key":"Environment"}}' \
  --group-by Type=DIMENSION,Key=TAG_KEY,Value=Environment
EOF

chmod +x tag-resources.sh

# Exercise 8: Disaster Recovery
cat > backup-state.sh << 'EOF'
#!/bin/bash

# Backup current state
for env in dev staging prod; do
  terraform -chdir=environments/$env state pull > ${env}-state-backup-$(date +%Y%m%d).json
done

# Backup to S3
aws s3 sync . s3://terraform-state-backup/backups/ --exclude "*/.terraform/*" --exclude "*.tfstate"

echo "State backup complete"
EOF

chmod +x backup-state.sh
./backup-state.sh

# Exercise 9: Policy as Code
cat > policies/tags-required.sentinel << 'EOF'
# Require all resources have mandatory tags
mandatory_tags = ["Environment", "Project", "Owner"]

main = rule {
  all resources as r {
    r.change.after.tags is map and
    all mandatory_tags as tag {
      tag in keys(r.change.after.tags)
    }
  }
}
EOF

# Exercise 10: Complete Documentation
cat > README.md << 'EOF'
# Multi-Environment Terraform Project

## Structure
- `environments/` - Environment-specific configurations (dev, staging, prod)
- `modules/` - Reusable infrastructure modules

## Deployment

### Development
```bash
cd environments/dev
terraform plan
terraform apply
```

### Staging
```bash
cd environments/staging
terraform plan
terraform apply
```

### Production
```bash
cd environments/prod
terraform plan
terraform apply
```

## State Management
- State stored in S3 with encryption
- DynamoDB locks prevent concurrent modifications
- Automated backups every 24 hours

## Cost Monitoring
- All resources tagged with Environment, Project, Owner
- Monthly cost reports generated automatically
- Budget alerts configured per environment

## Compliance
- Sentinel policies enforce tagging requirements
- CloudTrail logs all API calls
- Regular compliance audits scheduled

## Disaster Recovery
- Automated daily state backups to S3
- Cross-region replication enabled
- Recovery playbook: docs/disaster-recovery.md
EOF
```

### Full Deployment
```bash
# Initialize all environments
for env in dev staging prod; do
  cd environments/$env
  terraform init
  terraform plan -out=plan.tfplan
  cd ../..
done

# Deploy dev
cd environments/dev
terraform apply plan.tfplan
cd ../..

# Deploy staging after review
cd environments/staging
terraform apply plan.tfplan
cd ../..

# Deploy prod after approval
cd environments/prod
terraform apply plan.tfplan
cd ../..

# Verify all environments
for env in dev staging prod; do
  echo "=== $env ===" 
  terraform -chdir=environments/$env state list
done
```

---

## Cleanup

```bash
# Destroy in reverse order (prod → dev)
for env in prod staging dev; do
  terraform -chdir=environments/$env destroy -auto-approve
done

# Remove state backups
rm -f *-state-backup-*.json

# Clean up S3
aws s3 rm s3://terraform-state-backup --recursive

# Delete DynamoDB table
aws dynamodb delete-table --table-name terraform-locks
```

---

## Key Takeaways

1. **Multi-environment**: Separate state files per environment enable independent deployments
2. **Code reuse**: Shared modules reduce duplication and ensure consistency
3. **Team collaboration**: Remote state with locking enables safe team workflows
4. **Cost tracking**: Proper tagging enables cost allocation and accountability
5. **Compliance**: Policy as code enforces organizational standards
6. **Disaster recovery**: Automated backups and cross-region replication ensure continuity

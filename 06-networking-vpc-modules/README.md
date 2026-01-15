# 06 - Networking (VPC Modules)

## What You'll Learn
- VPC architecture patterns (single, multi-tier, multi-region)
- Reusable VPC modules with public/private subnets
- NAT gateways for private subnet internet access
- Network ACLs and route tables
- VPC peering and transit gateways concepts
- DNS and DHCP configuration
- Module composition for complex networks

## Prerequisites
- Completed **05-terraform-aws-labs** module
- AWS networking fundamentals
- VPC and subnet concepts
- Understanding of modules and reusability
- Basic security group knowledge

## Key Concepts

### VPC Architecture
Isolated network with public and private subnets across multiple AZs.

### Public Subnets
Route to Internet Gateway; instances have public IPs.

### Private Subnets
Route to NAT Gateway; instances have no direct internet access.

### NAT Gateway
Allows private subnet resources to reach internet (one-way).

### Route Tables
Define traffic routing rules per subnet.

### Network ACLs
Stateless firewall at subnet level; complements security groups.

## Hands-on Lab: Create Reusable VPC Module

### Step 1: Module Structure
```bash
mkdir -p ~/terraform-learning/06-vpc-lab/modules/vpc
cd ~/terraform-learning/06-vpc-lab
```

### Step 2: Create VPC Module Variables
**File: modules/vpc/variables.tf**
```hcl
variable "vpc_cidr" {
  type        = string
  description = "VPC CIDR block"
}

variable "environment" {
  type        = string
  description = "Environment name"
}

variable "enable_nat_gateway" {
  type        = bool
  default     = true
  description = "Enable NAT Gateway for private subnets"
}

variable "tags" {
  type        = map(string)
  default     = {}
  description = "Resource tags"
}
```

### Step 3: Create VPC Module Resources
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

data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true

  tags = merge(var.tags, { Name = "${var.environment}-vpc" })
}

# Public Subnets
resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 2, count.index)
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true

  tags = merge(var.tags, { Name = "${var.environment}-public-${count.index + 1}" })
}

# Private Subnets
resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 2, count.index + 2)
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = merge(var.tags, { Name = "${var.environment}-private-${count.index + 1}" })
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags   = merge(var.tags, { Name = "${var.environment}-igw" })
}

# Elastic IPs for NAT Gateways
resource "aws_eip" "nat" {
  count  = var.enable_nat_gateway ? 2 : 0
  domain = "vpc"
  tags   = merge(var.tags, { Name = "${var.environment}-eip-${count.index + 1}" })

  depends_on = [aws_internet_gateway.main]
}

# NAT Gateways (in public subnets)
resource "aws_nat_gateway" "main" {
  count         = var.enable_nat_gateway ? 2 : 0
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id

  tags = merge(var.tags, { Name = "${var.environment}-nat-${count.index + 1}" })
  depends_on = [aws_internet_gateway.main]
}

# Route Tables
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block      = "0.0.0.0/0"
    gateway_id      = aws_internet_gateway.main.id
  }

  tags = merge(var.tags, { Name = "${var.environment}-rt-public" })
}

resource "aws_route_table" "private" {
  count  = var.enable_nat_gateway ? 2 : 0
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main[count.index].id
  }

  tags = merge(var.tags, { Name = "${var.environment}-rt-private-${count.index + 1}" })
}

# Route Table Associations
resource "aws_route_table_association" "public" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  count          = var.enable_nat_gateway ? 2 : 0
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}
```

### Step 4: Create Outputs
**File: modules/vpc/outputs.tf**
```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "public_subnet_ids" {
  value = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}

output "nat_gateway_ips" {
  value = var.enable_nat_gateway ? aws_eip.nat[*].public_ip : []
}
```

### Step 5: Root Configuration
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

module "vpc" {
  source             = "./modules/vpc"
  vpc_cidr           = "10.0.0.0/16"
  environment        = "production"
  enable_nat_gateway = true

  tags = {
    Project = "MyApp"
  }
}
```

**File: outputs.tf**
```hcl
output "vpc_id" {
  value = module.vpc.vpc_id
}

output "public_subnets" {
  value = module.vpc.public_subnet_ids
}

output "private_subnets" {
  value = module.vpc.private_subnet_ids
}
```

### Step 6: Deploy
```bash
terraform init
terraform plan
terraform apply -auto-approve
```

**Expected Output:**
```
module.vpc.aws_vpc.main: Creating...
module.vpc.aws_subnet.public[0]: Creating...
module.vpc.aws_subnet.private[0]: Creating...
module.vpc.aws_nat_gateway.main[0]: Creating...

Outputs:
vpc_id = "vpc-1234567890abcdef0"
public_subnets = ["subnet-pub1", "subnet-pub2"]
private_subnets = ["subnet-priv1", "subnet-priv2"]
```

## Validation
✅ VPC created with correct CIDR block
✅ 2 public subnets in different AZs
✅ 2 private subnets in different AZs
✅ Internet Gateway attached to VPC
✅ 2 NAT Gateways created (one per AZ)
✅ Route tables configured correctly
✅ All resources properly tagged

## Cleanup
```bash
terraform destroy -auto-approve
```

## Common Mistakes
1. **NAT Gateway in private subnet** - Must be in public subnet
2. **Missing dependencies** - NAT needs IGW, use depends_on
3. **CIDR overlap** - Verify no overlapping subnets
4. **AZ mismatch** - Route table AZ must match subnet AZ
5. **Wrong route table association** - Verify correct RT per subnet

## Troubleshooting
| Issue | Solution |
|-------|----------|
| `Invalid CIDR block` | Verify CIDR is valid (10.0.0.0/16) |
| `NAT Gateway creation failed` | Ensure EIP allocated first |
| `Subnet creation failed` | Check CIDR doesn't overlap VPC CIDR |
| `Route not working` | Verify route table association |

## Next Steps
→ Move to **07-security-iam-kms** for security implementation!

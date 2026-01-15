# Solutions: Networking (VPC Modules)

## Solution 1: Create Basic VPC Module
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
  cidr_block = var.vpc_cidr
  
  tags = { Name = "${var.environment}-vpc" }
}
```

**File: modules/vpc/variables.tf**
```hcl
variable "vpc_cidr" {
  type = string
}

variable "environment" {
  type = string
}
```

**File: modules/vpc/outputs.tf**
```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}
```

**Root: main.tf**
```hcl
module "vpc_dev" {
  source      = "./modules/vpc"
  vpc_cidr    = "10.0.0.0/16"
  environment = "dev"
}

module "vpc_prod" {
  source      = "./modules/vpc"
  vpc_cidr    = "10.1.0.0/16"
  environment = "prod"
}
```

**Explanation:** Basic module with variables allows reuse with different values.

## Solution 2: Add Subnets to VPC Module
**File: modules/vpc/main.tf (add)**
```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 2, count.index)
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true
  
  tags = { Name = "${var.environment}-public-${count.index + 1}" }
}

resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 2, count.index + 2)
  availability_zone = data.aws_availability_zones.available.names[count.index]
  
  tags = { Name = "${var.environment}-private-${count.index + 1}" }
}
```

**File: modules/vpc/outputs.tf (add)**
```hcl
output "public_subnet_ids" {
  value = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}
```

**Explanation:** cidrsubnet() calculates /18 subnets from /16 VPC. count.index 0,1 for public; 2,3 for private.

## Solution 3: Create Internet Gateway and Routes
**File: modules/vpc/main.tf (add)**
```hcl
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  
  tags = { Name = "${var.environment}-igw" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block      = "0.0.0.0/0"
    gateway_id      = aws_internet_gateway.main.id
  }
  
  tags = { Name = "${var.environment}-rt-public" }
}

resource "aws_route_table_association" "public" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}
```

**Explanation:** Route table association maps route table to subnets. All traffic to 0.0.0.0/0 routes to IGW.

## Solution 4: Implement NAT Gateway
**File: modules/vpc/main.tf (add)**
```hcl
resource "aws_eip" "nat" {
  count  = 2
  domain = "vpc"
  
  tags = { Name = "${var.environment}-eip-${count.index + 1}" }
  depends_on = [aws_internet_gateway.main]
}

resource "aws_nat_gateway" "main" {
  count         = 2
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  
  tags = { Name = "${var.environment}-nat-${count.index + 1}" }
  depends_on = [aws_internet_gateway.main]
}

resource "aws_route_table" "private" {
  count  = 2
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main[count.index].id
  }
  
  tags = { Name = "${var.environment}-rt-private-${count.index + 1}" }
}

resource "aws_route_table_association" "private" {
  count          = 2
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}
```

**Explanation:** NAT Gateway in public subnet allows private instances outbound internet access.

## Solution 5: Module with Optional Components
**File: modules/vpc/variables.tf (add)**
```hcl
variable "enable_nat_gateway" {
  type        = bool
  default     = true
  description = "Enable NAT Gateway"
}

variable "enable_flow_logs" {
  type        = bool
  default     = false
  description = "Enable VPC Flow Logs"
}
```

**File: modules/vpc/main.tf (update NAT resources)**
```hcl
resource "aws_eip" "nat" {
  count  = var.enable_nat_gateway ? 2 : 0
  domain = "vpc"
}

resource "aws_nat_gateway" "main" {
  count  = var.enable_nat_gateway ? 2 : 0
  # ... rest of config
}

resource "aws_route_table" "private" {
  count = var.enable_nat_gateway ? 2 : 0
  # ... rest of config
}

# Flow Logs
resource "aws_flow_log" "vpc" {
  count                   = var.enable_flow_logs ? 1 : 0
  iam_role_arn            = aws_iam_role.flow_log[0].arn
  log_destination         = aws_cloudwatch_log_group.vpc_flow_log[0].arn
  traffic_type            = "ALL"
  vpc_id                  = aws_vpc.main.id
}
```

**Explanation:** count = condition ? 2 : 0 creates resources conditionally.

## Solution 6: Multi-Environment Module Usage
**Root: main.tf**
```hcl
locals {
  common_tags = {
    Project     = "MyApp"
    ManagedBy   = "Terraform"
  }
}

module "vpc_dev" {
  source             = "./modules/vpc"
  vpc_cidr           = "10.0.0.0/16"
  environment        = "dev"
  enable_nat_gateway = false
}

module "vpc_staging" {
  source             = "./modules/vpc"
  vpc_cidr           = "10.1.0.0/16"
  environment        = "staging"
  enable_nat_gateway = true
}

module "vpc_prod" {
  source             = "./modules/vpc"
  vpc_cidr           = "10.2.0.0/16"
  environment        = "prod"
  enable_nat_gateway = true
}
```

**Root: outputs.tf**
```hcl
output "vpc_ids" {
  value = {
    dev     = module.vpc_dev.vpc_id
    staging = module.vpc_staging.vpc_id
    prod    = module.vpc_prod.vpc_id
  }
}
```

**Explanation:** Single module definition reused for 3 environments with different configs.

## Solution 7: Network ACLs Configuration
**File: modules/vpc/main.tf (add)**
```hcl
resource "aws_network_acl" "public" {
  vpc_id     = aws_vpc.main.id
  subnet_ids = aws_subnet.public[*].id
  
  ingress {
    protocol   = "tcp"
    rule_no    = 100
    action     = "allow"
    cidr_block = "0.0.0.0/0"
    from_port  = 80
    to_port    = 80
  }
  
  ingress {
    protocol   = "tcp"
    rule_no    = 110
    action     = "allow"
    cidr_block = "0.0.0.0/0"
    from_port  = 443
    to_port    = 443
  }
  
  egress {
    protocol   = "-1"
    rule_no    = 100
    action     = "allow"
    cidr_block = "0.0.0.0/0"
    from_port  = 0
    to_port    = 0
  }
}

resource "aws_network_acl" "private" {
  vpc_id     = aws_vpc.main.id
  subnet_ids = aws_subnet.private[*].id
  
  ingress {
    protocol   = "tcp"
    rule_no    = 100
    action     = "allow"
    cidr_block = var.vpc_cidr
    from_port  = 0
    to_port    = 65535
  }
  
  egress {
    protocol   = "-1"
    rule_no    = 100
    action     = "allow"
    cidr_block = "0.0.0.0/0"
    from_port  = 0
    to_port    = 0
  }
}
```

**Explanation:** NACLs are stateless. Need explicit ingress and egress rules.

## Solution 8: VPC with Secondary CIDR
**File: modules/vpc/variables.tf (add)**
```hcl
variable "secondary_cidr" {
  type        = string
  default     = ""
  description = "Secondary CIDR block (optional)"
}
```

**File: modules/vpc/main.tf (add)**
```hcl
resource "aws_vpc_ipv4_cidr_block_association" "secondary" {
  count             = var.secondary_cidr != "" ? 1 : 0
  vpc_id            = aws_vpc.main.id
  cidr_block        = var.secondary_cidr
}

resource "aws_subnet" "secondary" {
  count      = var.secondary_cidr != "" ? 1 : 0
  vpc_id     = aws_vpc.main.id
  cidr_block = var.secondary_cidr
}
```

**Explanation:** Secondary CIDR allows expansion without recreating VPC.

## Solution 9: Create Reusable Networking Module Library
**modules/vpc/main.tf** - VPC + Subnets + Routes
**modules/vpc_endpoints/main.tf** - S3, DynamoDB VPC endpoints
**modules/security/main.tf** - Network ACLs, default security group

**Root: main.tf**
```hcl
module "vpc" {
  source      = "./modules/vpc"
  vpc_cidr    = "10.0.0.0/16"
  environment = "prod"
}

module "vpc_endpoints" {
  source  = "./modules/vpc_endpoints"
  vpc_id  = module.vpc.vpc_id
  subnets = module.vpc.private_subnet_ids
}

module "network_security" {
  source  = "./modules/security"
  vpc_id  = module.vpc.vpc_id
  subnets = concat(module.vpc.public_subnet_ids, module.vpc.private_subnet_ids)
}
```

**Explanation:** Modular approach separates network concerns into independent modules.

## Solution 10: Module with Data Sources
**File: modules/vpc/main.tf (updated with data sources)**
```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_subnet" "public" {
  count             = var.subnet_count
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 2, count.index)
  availability_zone = data.aws_availability_zones.available.names[count.index % length(data.aws_availability_zones.available.names)]
}
```

**File: modules/vpc/variables.tf (add)**
```hcl
variable "subnet_count" {
  type    = number
  default = 2
}
```

**File: modules/vpc/outputs.tf (add)**
```hcl
output "azs_used" {
  value = data.aws_availability_zones.available.names
}
```

**Explanation:** Data sources fetch current AWS metadata; makes module dynamic and region-aware.

# Solutions: Modules and Reusability

## Solution 1: Create Simple Module
**File: modules/s3_bucket/variables.tf**
```hcl
variable "bucket_name" {
  type        = string
  description = "Name of S3 bucket"
}

variable "environment" {
  type        = string
  description = "Environment name"
}
```

**File: modules/s3_bucket/main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

resource "aws_s3_bucket" "main" {
  bucket = "${var.bucket_name}-${var.environment}"
  
  tags = {
    Name        = var.bucket_name
    Environment = var.environment
  }
}
```

**File: modules/s3_bucket/outputs.tf**
```hcl
output "bucket_id" {
  value = aws_s3_bucket.main.id
}

output "bucket_arn" {
  value = aws_s3_bucket.main.arn
}

output "bucket_region" {
  value = aws_s3_bucket.main.region
}
```

**Explanation:** Module directory contains three files: variables (inputs), main (resources), outputs (results). This is the minimal module structure.

## Solution 2: Module with Variable Validation
**File: modules/compute/variables.tf**
```hcl
variable "instance_type" {
  type        = string
  description = "EC2 instance type"
  
  validation {
    condition     = contains(["t2.micro", "t2.small", "t2.medium"], var.instance_type)
    error_message = "Instance type must be t2.micro, t2.small, or t2.medium."
  }
}

variable "environment" {
  type        = string
  description = "Environment name"
  
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}
```

**File: modules/compute/main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

resource "aws_instance" "main" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = var.instance_type
  
  tags = {
    Environment = var.environment
  }
}
```

**Explanation:** Validation blocks prevent invalid inputs at module call time, enforcing constraints across all uses.

## Solution 3: Call Local Module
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

module "s3_dev" {
  source      = "./modules/s3_bucket"
  bucket_name = "app-data"
  environment = "dev"
}

module "s3_prod" {
  source      = "./modules/s3_bucket"
  bucket_name = "app-data"
  environment = "prod"
}
```

**File: outputs.tf**
```hcl
output "dev_bucket" {
  value = module.s3_dev.bucket_id
}

output "prod_bucket" {
  value = module.s3_prod.bucket_id
}
```

**Commands:**
```bash
terraform init
terraform plan
# Shows 2 separate s3 buckets

terraform apply -auto-approve
# Creates: app-data-dev and app-data-prod
```

**Explanation:** Source = "./modules/s3_bucket" calls local module. Each module instance can pass different variables.

## Solution 4: Module with Outputs
**File: modules/network/variables.tf**
```hcl
variable "vpc_name" {
  type = string
}

variable "cidr_block" {
  type    = string
  default = "10.0.0.0/16"
}
```

**File: modules/network/main.tf**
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
  cidr_block = var.cidr_block
  tags = { Name = var.vpc_name }
}

resource "aws_subnet" "main" {
  vpc_id     = aws_vpc.main.id
  cidr_block = cidrsubnet(var.cidr_block, 2, 0)
  tags = { Name = "${var.vpc_name}-subnet" }
}

resource "aws_security_group" "main" {
  vpc_id      = aws_vpc.main.id
  description = "Security group for ${var.vpc_name}"
  
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = { Name = "${var.vpc_name}-sg" }
}
```

**File: modules/network/outputs.tf**
```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_id" {
  value = aws_subnet.main.id
}

output "sg_id" {
  value = aws_security_group.main.id
}

output "sg_name" {
  value = aws_security_group.main.name
}
```

**Root: main.tf**
```hcl
module "network" {
  source   = "./modules/network"
  vpc_name = "app-vpc"
}

resource "aws_instance" "web" {
  ami             = "ami-0c02fb55731490381"
  instance_type   = "t2.micro"
  subnet_id       = module.network.subnet_id
  security_groups = [module.network.sg_id]
}
```

**Explanation:** Module outputs connect to root configuration. EC2 placed in subnet and SG from module outputs.

## Solution 5: Module with Optional Variables
**File: modules/database/variables.tf**
```hcl
variable "db_name" {
  type        = string
  description = "Database name (required)"
}

variable "instance_class" {
  type        = string
  default     = "db.t3.micro"
  description = "Instance class (optional)"
}

variable "storage" {
  type        = number
  default     = 20
  description = "Storage in GB (optional)"
}
```

**File: modules/database/main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

resource "aws_db_instance" "main" {
  identifier       = var.db_name
  instance_class   = var.instance_class
  allocated_storage = var.storage
  engine           = "mysql"
  # Additional config...
}
```

**Root: main.tf**
```hcl
# With custom values
module "prod_db" {
  source           = "./modules/database"
  db_name          = "prod-mysql"
  instance_class   = "db.t3.small"
  storage          = 100
}

# Using defaults
module "dev_db" {
  source  = "./modules/database"
  db_name = "dev-mysql"
}
```

**Explanation:** Optional variables use default values. Module consumers can override or use defaults.

## Solution 6: Nested Modules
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
}

resource "aws_subnet" "main" {
  vpc_id     = aws_vpc.main.id
  cidr_block = cidrsubnet(var.vpc_cidr, 2, 0)
}

variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"
}

output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_id" {
  value = aws_subnet.main.id
}
```

**File: modules/network_with_security/main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

module "vpc" {
  source   = "../vpc"
  vpc_cidr = var.vpc_cidr
}

resource "aws_security_group" "main" {
  vpc_id = module.vpc.vpc_id
  # SG configuration
}

variable "vpc_cidr" {
  type = string
}

output "vpc_id" {
  value = module.vpc.vpc_id
}
```

**Root: main.tf**
```hcl
module "network" {
  source  = "./modules/network_with_security"
  vpc_cidr = "10.0.0.0/16"
}
```

**Explanation:** Parent module calls child module. Resources depend on child module outputs.

## Solution 7: Module from Terraform Registry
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

module "consul" {
  source  = "hashicorp/consul/aws"
  version = "0.1.0"
  
  datacenter       = "us-east-1a"
  environment      = "dev"
  key_prefix       = "consul"
  num_consul_nodes = 3
}
```

**Commands:**
```bash
terraform init
# Downloads module from registry

terraform plan
# Shows Consul cluster resources

terraform apply
```

**Explanation:** Source = "hashicorp/consul/aws" automatically downloads from registry.

## Solution 8: Reusable Module Library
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

locals {
  common_tags = {
    Project     = "MyApp"
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}

module "web_server" {
  source = "./modules/web_server"
  
  instance_type = "t3.micro"
  tags          = local.common_tags
}

module "storage" {
  source = "./modules/storage"
  
  bucket_name = "app-storage"
  tags        = local.common_tags
}

module "monitoring" {
  source = "./modules/monitoring"
  
  instance_id   = module.web_server.instance_id
  sns_topic     = module.storage.notification_topic
  tags          = local.common_tags
}
```

**Explanation:** Multiple modules with shared tags. Each module independent but connected through outputs.

## Solution 9: Module Documentation
**File: modules/app_tier/README.md**
```markdown
# App Tier Module

Provisions application tier resources (EC2, Load Balancer, Auto Scaling).

## Required Variables

| Variable | Type | Description |
|----------|------|-------------|
| app_name | string | Application name |
| instance_type | string | EC2 instance type |
| min_size | number | Min instances in ASG |
| max_size | number | Max instances in ASG |

## Optional Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| environment | string | dev | Environment name |
| tags | map(string) | {} | Resource tags |

## Outputs

| Output | Description |
|--------|-------------|
| alb_dns | Load balancer DNS name |
| asg_name | Auto Scaling Group name |
| sg_id | Security Group ID |

## Example Usage

\`\`\`hcl
module "app" {
  source = "./modules/app_tier"
  
  app_name      = "web"
  instance_type = "t3.small"
  min_size      = 2
  max_size      = 10
}
\`\`\`
```

**Explanation:** Good documentation helps team members use modules correctly without reading code.

## Solution 10: Module Versioning Pattern
**File: modules/lambda_function/v1/main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

variable "function_name" {
  type = string
}

resource "aws_lambda_function" "main" {
  filename      = "lambda_v1.zip"
  function_name = var.function_name
  role          = aws_iam_role.main.arn
  handler       = "index.handler"
  runtime       = "python3.9"
}

resource "aws_iam_role" "main" {
  name = "${var.function_name}-role"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "lambda.amazonaws.com"
      }
    }]
  })
}

output "function_arn" {
  value = aws_lambda_function.main.arn
}
```

**File: modules/lambda_function/v2/main.tf**
```hcl
# Enhanced version with environment variables, VPC config, etc.
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

variable "function_name" {
  type = string
}

variable "environment_vars" {
  type    = map(string)
  default = {}
}

resource "aws_lambda_function" "main" {
  filename      = "lambda_v2.zip"
  function_name = var.function_name
  role          = aws_iam_role.main.arn
  handler       = "index.handler"
  runtime       = "python3.11"
  timeout       = 30
  
  environment {
    variables = var.environment_vars
  }
}

# Same IAM role...
```

**Root: main.tf**
```hcl
module "lambda_v1" {
  source        = "./modules/lambda_function/v1"
  function_name = "legacy-function"
}

module "lambda_v2" {
  source           = "./modules/lambda_function/v2"
  function_name    = "modern-function"
  environment_vars = { LOG_LEVEL = "DEBUG" }
}
```

**Explanation:** Different versions coexist. Each version in separate directory, called independently.

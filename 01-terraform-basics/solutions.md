# Solutions: Terraform Basics

## Solution 1: Initialize First Project
**Command:**
```bash
mkdir -p ~/terraform-learning/ex-1-init
cd ~/terraform-learning/ex-1-init
terraform init
ls -la  # Verify .terraform/ directory exists
```

**Explanation:** `terraform init` downloads required provider plugins and prepares the working directory. Must run before any other terraform command.

## Solution 2: Create Simple Provider Configuration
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
```

**Validation:**
```bash
terraform init
terraform validate
# Output: Success! The configuration is valid.
```

**Explanation:** `terraform validate` checks syntax without requiring AWS credentials. It's useful for catching errors early.

## Solution 3: Create an S3 Bucket
**File: main.tf (add to previous)**
```hcl
resource "aws_s3_bucket" "my_bucket" {
  bucket = "learning-bucket-${data.aws_caller_identity.current.account_id}-${formatdate("YYYY-MM-DD-hhmm", timestamp())}"

  tags = {
    Name        = "Learning-Bucket"
    Environment = "Development"
  }
}

data "aws_caller_identity" "current" {}
```

**Commands:**
```bash
terraform plan
terraform apply -auto-approve  # For automation, auto-approve

# Verify in AWS
aws s3 ls
```

**Explanation:** S3 bucket names must be globally unique. Using account ID and timestamp ensures uniqueness. Data source `aws_caller_identity` gets current AWS account ID.

## Solution 4: Add Input Variables
**File: variables.tf**
```hcl
variable "bucket_name_prefix" {
  type        = string
  default     = "learning-bucket"
  description = "Prefix for S3 bucket name"
}

variable "aws_region" {
  type        = string
  default     = "us-east-1"
  description = "AWS region"
}

variable "environment" {
  type        = string
  default     = "development"
  description = "Environment name"
  validation {
    condition     = contains(["development", "staging", "production"], var.environment)
    error_message = "Environment must be development, staging, or production."
  }
}
```

**File: main.tf (updated)**
```hcl
provider "aws" {
  region = var.aws_region
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "${var.bucket_name_prefix}-${data.aws_caller_identity.current.account_id}"

  tags = {
    Name        = var.bucket_name_prefix
    Environment = var.environment
  }
}
```

**Test with variables:**
```bash
terraform plan -var="environment=production"
terraform apply -var="environment=production"
```

**Explanation:** Variables allow reusing the same configuration for different environments. Validation rules ensure only valid values are accepted.

## Solution 5: Create Output Values
**File: outputs.tf**
```hcl
output "bucket_id" {
  value       = aws_s3_bucket.my_bucket.id
  description = "S3 bucket ID"
}

output "bucket_arn" {
  value       = aws_s3_bucket.my_bucket.arn
  description = "S3 bucket ARN"
}

output "bucket_region" {
  value       = aws_s3_bucket.my_bucket.region
  description = "AWS region of bucket"
}
```

**View outputs:**
```bash
terraform apply
# Outputs appear at end of apply

terraform output  # View just outputs
terraform output bucket_id  # Get single value
```

**Explanation:** Outputs expose important information about created resources. Useful for scripts, monitoring, or passing to other systems.

## Solution 6: Create EC2 Instance with Variables
**File: variables.tf (add)**
```hcl
variable "instance_type" {
  type        = string
  default     = "t2.micro"
  description = "EC2 instance type (free tier eligible)"
}

variable "instance_name" {
  type        = string
  default     = "MyInstance"
  description = "Name tag for EC2 instance"
}
```

**File: main.tf (add)**
```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = var.instance_type

  tags = {
    Name = var.instance_name
  }
}
```

**File: outputs.tf (add)**
```hcl
output "instance_id" {
  value       = aws_instance.web.id
  description = "EC2 instance ID"
}

output "instance_public_ip" {
  value       = aws_instance.web.public_ip
  description = "EC2 public IP"
}
```

**Deploy:**
```bash
terraform plan
terraform apply -var="instance_name=WebServer"
```

**Explanation:** Data sources query AWS to get current AMI IDs. This ensures you always use the latest Amazon Linux 2 AMI without manual updates.

## Solution 7: Use Data Sources
**File: main.tf (add)**
```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

# Reference in resource
resource "aws_instance" "web" {
  ami               = data.aws_ami.amazon_linux.id
  instance_type     = var.instance_type
  availability_zone = data.aws_availability_zones.available.names[0]

  tags = {
    Name = var.instance_name
  }
}
```

**Verify resolved values:**
```bash
terraform plan
# Look for: availability_zone = "us-east-1a" (resolved value, not variable)
```

**Explanation:** Data sources fetch existing AWS resources or metadata. They're read-only and useful for dynamic configuration based on current AWS state.

## Solution 8: Create Multiple Resources
**File: vpc.tf**
```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true

  tags = {
    Name = "main-vpc"
  }
}

resource "aws_subnet" "main" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = data.aws_availability_zones.available.names[0]

  tags = {
    Name = "main-subnet"
  }
}
```

**File: security.tf**
```hcl
resource "aws_security_group" "allow_ssh" {
  vpc_id      = aws_vpc.main.id
  name        = "allow-ssh"
  description = "Allow SSH traffic"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # Only for learning! Use restricted IPs in production
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

**File: ec2.tf (updated)**
```hcl
resource "aws_instance" "web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = var.instance_type
  subnet_id              = aws_subnet.main.id
  vpc_security_group_ids = [aws_security_group.allow_ssh.id]

  tags = {
    Name = var.instance_name
  }
}
```

**File: outputs.tf (add)**
```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_id" {
  value = aws_subnet.main.id
}
```

**Explanation:** Resources reference each other using `resource_type.name.attribute` syntax. Terraform automatically determines creation order based on dependencies.

## Solution 9: Import Existing Resource
**Create instance manually:** AWS Console → EC2 → Launch instance (note instance ID)

**File: main.tf (add)**
```hcl
resource "aws_instance" "existing" {
  # Configuration will be populated by import
  tags = {
    Name = "ImportedInstance"
  }
}
```

**Import command:**
```bash
terraform import aws_instance.existing <instance-id-from-console>
# Example: terraform import aws_instance.existing i-0123456789abcdef

terraform plan  # Should show no changes
```

**Explanation:** Import allows managing existing AWS resources with Terraform. Useful when adopting IaC for existing infrastructure.

## Solution 10: Organize Code with Separate Files
**Final structure:**
```
project/
├── main.tf          # provider block only
├── variables.tf     # all variable definitions
├── outputs.tf       # all output definitions
├── vpc.tf           # VPC and subnet resources
├── security.tf      # security group resources
├── ec2.tf           # EC2 instance resources
└── .terraform/      # (auto-created)
```

**Commands:**
```bash
# Verify code is valid
terraform validate

# Show what will be created (should match before reorganizing)
terraform plan > plan_before.txt

# After reorganizing, plan should show no changes
terraform plan

# Apply if satisfied
terraform apply
```

**Explanation:** Organizing code by topic (vpc.tf, security.tf, ec2.tf) makes large projects easier to navigate and maintain.

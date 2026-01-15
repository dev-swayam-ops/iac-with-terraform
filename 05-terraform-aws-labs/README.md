# 05 - Terraform AWS Labs

## What You'll Learn
- Real-world AWS provisioning scenarios
- Networking: VPC, subnets, security groups
- Compute: EC2, Auto Scaling, Load Balancers
- Storage: S3, EBS volumes, snapshots
- Databases: RDS, DynamoDB basics
- IAM: Roles, policies, permissions
- Multi-resource dependencies and orchestration

## Prerequisites
- Completed **04-modules-and-reusability** module
- Module design and structure knowledge
- Strong HCL and Terraform fundamentals
- AWS account with appropriate permissions
- Understanding of AWS architecture

## Key Concepts

### Application Tier Architecture
Web servers behind load balancer with auto-scaling.

### Network Architecture
VPC with public/private subnets across availability zones.

### Database Tier
RDS instances with backup and monitoring configuration.

### Security Model
Least privilege IAM, security groups controlling access.

### High Availability
Multiple instances, load balancing, failover capabilities.

## Hands-on Lab: Deploy 3-Tier Application

### Step 1: Create Network Module
**File: modules/networking/main.tf**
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
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  
  tags = { Name = var.environment }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 2, 0)
  availability_zone       = data.aws_availability_zones.available.names[0]
  map_public_ip_on_launch = true
  
  tags = { Name = "${var.environment}-public" }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags = { Name = var.environment }
}

data "aws_availability_zones" "available" {
  state = "available"
}

variable "vpc_cidr" {
  type = string
}

variable "environment" {
  type = string
}

output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_id" {
  value = aws_subnet.public.id
}
```

### Step 2: Create Compute Module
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

resource "aws_security_group" "web" {
  vpc_id      = var.vpc_id
  description = "Security group for web servers"
  
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = { Name = "${var.environment}-web" }
}

resource "aws_instance" "web" {
  count                = var.instance_count
  ami                  = data.aws_ami.amazon_linux.id
  instance_type        = var.instance_type
  subnet_id            = var.subnet_id
  vpc_security_group_ids = [aws_security_group.web.id]
  
  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    systemctl enable httpd
    echo "Server $(hostname -f)" > /var/www/html/index.html
  EOF
  )
  
  tags = { Name = "${var.environment}-web-${count.index + 1}" }
}

variable "vpc_id" {
  type = string
}

variable "subnet_id" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}

variable "instance_count" {
  type    = number
  default = 2
}

variable "environment" {
  type = string
}

output "instance_ids" {
  value = aws_instance.web[*].id
}

output "security_group_id" {
  value = aws_security_group.web.id
}
```

### Step 3: Root Configuration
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

module "networking" {
  source      = "./modules/networking"
  vpc_cidr    = "10.0.0.0/16"
  environment = "production"
}

module "compute" {
  source           = "./modules/compute"
  vpc_id           = module.networking.vpc_id
  subnet_id        = module.networking.subnet_id
  instance_type    = "t2.micro"
  instance_count   = 2
  environment      = "production"
}
```

**File: outputs.tf**
```hcl
output "instance_ids" {
  value = module.compute.instance_ids
}

output "vpc_id" {
  value = module.networking.vpc_id
}
```

### Step 4: Deploy
```bash
mkdir -p ~/terraform-learning/05-aws-labs
cd ~/terraform-learning/05-aws-labs
mkdir -p modules/networking modules/compute

# Copy files above

terraform init
terraform plan
terraform apply -auto-approve
```

**Expected Output:**
```
module.networking.aws_vpc.main: Creating...
module.compute.aws_security_group.web: Creating...
module.compute.aws_instance.web[0]: Creating...
module.compute.aws_instance.web[1]: Creating...

Outputs:
instance_ids = ["i-0123456789abcdef0", "i-0123456789abcdef1"]
vpc_id = "vpc-1234567890abcdef0"
```

## Validation
✅ VPC created with public subnet
✅ Internet Gateway attached to VPC
✅ Security group allows HTTP/HTTPS
✅ 2 EC2 instances running
✅ Instances accessible via public IP
✅ Web server responding on port 80
✅ All resources tagged correctly

## Cleanup
```bash
terraform destroy -auto-approve
```

## Common Mistakes
1. **Security group attached to wrong VPC** - Verify vpc_id matches
2. **No public IP assigned** - Enable map_public_ip_on_launch on subnet
3. **Forgot ingress rules** - Add all needed security group rules
4. **Wrong AMI** - Use data source for latest, don't hardcode
5. **Missing dependencies** - Module ordering matters

## Troubleshooting
| Issue | Solution |
|-------|----------|
| `Instance has no public IP` | Enable public IP on subnet, check SG |
| `Connection refused on port 80` | Verify security group ingress rule |
| `Instance won't start` | Check user_data syntax, IAM permissions |
| `Subnet exhausted` | CIDR block too small, adjust subnet calculation |

## Next Steps
→ Continue building real-world scenarios and enterprise patterns!

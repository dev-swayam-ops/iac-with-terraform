# Cheatsheet: Terraform Basics

## Core Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `terraform init` | Initialize working directory | `terraform init` |
| `terraform validate` | Check configuration syntax | `terraform validate` |
| `terraform plan` | Show planned changes | `terraform plan` |
| `terraform apply` | Apply configuration changes | `terraform apply` |
| `terraform destroy` | Delete all resources | `terraform destroy` |
| `terraform fmt` | Format HCL files | `terraform fmt -recursive` |
| `terraform console` | Interactive console for testing | `terraform console` |

## File Syntax Reference

### Provider Block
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

### Resource Definition
```hcl
resource "aws_s3_bucket" "example" {
  bucket = "my-bucket-name"
  
  tags = {
    Name = "MyBucket"
  }
}
```

### Variable Definition
```hcl
variable "instance_type" {
  type        = string
  default     = "t2.micro"
  description = "EC2 instance type"
  
  validation {
    condition     = contains(["t2.micro", "t2.small"], var.instance_type)
    error_message = "Invalid instance type."
  }
}
```

### Output Definition
```hcl
output "instance_id" {
  value       = aws_instance.web.id
  description = "EC2 instance ID"
  sensitive   = false
}
```

### Data Source
```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*"]
  }
}
```

## Command Options

| Option | Purpose | Example |
|--------|---------|---------|
| `-var="key=value"` | Pass input variable | `terraform apply -var="region=us-west-2"` |
| `-var-file=file.tfvars` | Load variables from file | `terraform apply -var-file=prod.tfvars` |
| `-auto-approve` | Skip approval prompt | `terraform apply -auto-approve` |
| `-target=resource` | Target specific resource | `terraform apply -target=aws_s3_bucket.example` |
| `-lock=false` | Don't lock state file | `terraform apply -lock=false` |
| `-out=plan.out` | Save plan to file | `terraform plan -out=plan.out` |

## Referencing Resources

| Syntax | Purpose | Example |
|--------|---------|---------|
| `resource_type.name.attribute` | Reference resource attribute | `aws_instance.web.id` |
| `var.variable_name` | Reference input variable | `var.instance_type` |
| `data.source_type.name.attribute` | Reference data source | `data.aws_ami.ubuntu.id` |
| `local.local_name` | Reference local value | `local.environment` |
| `aws_instance.web[0].id` | Reference from list/count | `aws_instance.web[count.index].id` |

## State Management

| Command | Purpose | Example |
|---------|---------|---------|
| `terraform state list` | List resources in state | `terraform state list` |
| `terraform state show resource` | Show resource details | `terraform state show aws_instance.web` |
| `terraform state rm resource` | Remove from state (keep AWS) | `terraform state rm aws_instance.web` |
| `terraform import resource id` | Import existing resource | `terraform import aws_instance.web i-123abc` |
| `terraform refresh` | Sync state with real resources | `terraform refresh` |

## Variable Types

| Type | Description | Example |
|------|-------------|---------|
| `string` | Text value | `var.region = "us-east-1"` |
| `number` | Integer or float | `var.instance_count = 3` |
| `bool` | True or false | `var.enable_public_ip = true` |
| `list(type)` | Ordered collection | `var.azs = ["us-east-1a", "us-east-1b"]` |
| `map(type)` | Key-value pairs | `var.tags = { Name = "Web", Env = "Dev" }` |
| `object` | Complex structure | `var.config = { size = 10, enabled = true }` |

## Common Attributes

| AWS Resource | Key Attributes |
|--------------|----------------|
| `aws_instance` | id, public_ip, private_ip, security_groups |
| `aws_s3_bucket` | id, arn, region, bucket |
| `aws_vpc` | id, cidr_block |
| `aws_subnet` | id, vpc_id, cidr_block, availability_zone |
| `aws_security_group` | id, name, vpc_id |

## Quick Reference

**Minimal Configuration:**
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

resource "aws_s3_bucket" "example" {
  bucket = "my-unique-bucket-name"
}
```

**Common Workflow:**
```bash
terraform init              # First time setup
terraform validate          # Check syntax
terraform plan              # Preview changes
terraform apply             # Create resources
terraform destroy           # Delete resources
```

**Check State:**
```bash
terraform state list        # See resources
terraform show              # Detailed state view
```

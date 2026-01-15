# 01 - Terraform Basics

## What You'll Learn
- HCL (HashiCorp Configuration Language) syntax fundamentals
- Writing your first Terraform configuration
- Core concepts: providers, resources, variables, and outputs
- Terraform workflow: init → plan → apply → destroy
- Managing resource state
- Using input variables and outputs effectively

## Prerequisites
- Completed **00-setup-and-tooling** module
- Terraform v1.0+ installed
- AWS credentials configured
- Basic text editor or VS Code
- Understanding of IaC concepts

## Key Concepts

### Providers
Plugins that interact with APIs (AWS, Azure, GCP). Each resource needs a provider.

### Resources
Infrastructure objects like EC2 instances, S3 buckets, security groups.

### Variables
Input values to make configurations reusable. Type: string, number, bool, list, map.

### Outputs
Values returned after Terraform creates resources. Useful for other tools or scripts.

### State File
Database tracking all created resources. Must be protected and never deleted.

### Terraform Workflow
1. **init** - Download providers and initialize working directory
2. **plan** - Show what will be created/modified/deleted
3. **apply** - Execute the plan and create resources
4. **destroy** - Delete all resources

## Hands-on Lab: Create First AWS Instance

### Step 1: Initialize Terraform
```bash
mkdir -p ~/terraform-learning/01-first-instance
cd ~/terraform-learning/01-first-instance
terraform init
```

**Expected Output:**
```
Initializing the backend...
Initializing provider plugins...
Terraform has been successfully configured!
```

### Step 2: Create Main Configuration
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
  region = var.aws_region
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = var.instance_type

  tags = {
    Name        = "Terraform-First-Instance"
    Environment = "Learning"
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
```

### Step 3: Create Variables
**File: variables.tf**
```hcl
variable "aws_region" {
  type        = string
  default     = "us-east-1"
  description = "AWS region for resources"
}

variable "instance_type" {
  type        = string
  default     = "t2.micro"
  description = "EC2 instance type"
}
```

### Step 4: Create Outputs
**File: outputs.tf**
```hcl
output "instance_id" {
  value       = aws_instance.web.id
  description = "EC2 instance ID"
}

output "instance_public_ip" {
  value       = aws_instance.web.public_ip
  description = "EC2 public IP address"
}
```

### Step 5: Plan and Review
```bash
terraform plan
```

**Expected Output:**
```
Terraform will perform the following actions:
  # aws_instance.web will be created
  + resource "aws_instance" "web" {
      + ami                    = "ami-0c02fb55731490381"
      + instance_type          = "t2.micro"
      + tags                   = {
          + "Environment" = "Learning"
          + "Name"        = "Terraform-First-Instance"
        }
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

### Step 6: Apply Configuration
```bash
terraform apply
```

**Expected Output:**
```
Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

aws_instance.web: Creating...
aws_instance.web: Creation complete after 30s

Outputs:
instance_id = "i-0abc123def456ghi"
instance_public_ip = "54.123.45.67"
```

### Step 7: Verify in AWS Console
- Go to EC2 Dashboard
- Check Instances section
- You should see "Terraform-First-Instance" running

## Validation
✅ Terraform initialized successfully
✅ `terraform plan` shows 1 resource to create
✅ `terraform apply` executes without errors
✅ EC2 instance appears in AWS Console
✅ Outputs display instance ID and public IP
✅ `terraform.tfstate` file created

## Cleanup
```bash
terraform destroy

# Confirm with: yes
```

## Common Mistakes
1. **Forgetting `terraform init`** - Must run before any other command
2. **Not saving plan output** - Useful for code review before apply
3. **Hardcoding values** - Use variables instead
4. **Ignoring state file** - Never delete or move it without backup
5. **Wrong AWS region** - Verify before applying

## Troubleshooting
| Issue | Solution |
|-------|----------|
| `Provider not found` | Run `terraform init` again |
| `Invalid resource type` | Check spelling and AWS provider docs |
| `Access Denied` | Verify AWS credentials with `aws sts get-caller-identity` |
| `State file conflict` | Don't edit state file manually; use terraform commands |

## Next Steps
→ Move to **02-terraform-language-hcl** to master HCL syntax!

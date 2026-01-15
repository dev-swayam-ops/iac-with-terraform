# 02 - Terraform Language (HCL)

## What You'll Learn
- HCL (HashiCorp Configuration Language) syntax and structure
- Data types: strings, numbers, booleans, lists, maps, and objects
- Expressions, interpolation, and functions
- Conditional logic and for loops
- Variable validation and locals
- Resource meta-arguments (count, for_each, depends_on)
- Best practices for readable and maintainable code

## Prerequisites
- Completed **01-terraform-basics** module
- Understanding of basic Terraform workflow
- Familiarity with variables and outputs
- Text editor or VS Code with HCL support

## Key Concepts

### Variables
Input values with types and optional validation.

### Locals
Fixed values computed once per configuration.

### Expressions
HCL computations using functions, operators, and interpolation.

### Meta-arguments
Special arguments available on all resources (count, for_each, depends_on, provider).

### Functions
Built-in HCL functions: length(), join(), lookup(), conditional expressions.

### Conditional Logic
`condition ? true_value : false_value` syntax for dynamic configurations.

## Hands-on Lab: Build Multi-Environment Configuration

### Step 1: Setup Project
```bash
mkdir -p ~/terraform-learning/02-hcl-lab
cd ~/terraform-learning/02-hcl-lab
terraform init
```

### Step 2: Create Variables with Validation
**File: variables.tf**
```hcl
variable "environment" {
  type        = string
  description = "Environment name"
  
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "instance_count" {
  type        = number
  default     = 1
  description = "Number of EC2 instances"
  
  validation {
    condition     = var.instance_count > 0 && var.instance_count <= 10
    error_message = "Instance count must be between 1 and 10."
  }
}

variable "tags" {
  type = map(string)
  default = {
    Project = "Learning"
  }
  description = "Resource tags"
}
```

### Step 3: Define Locals and Expressions
**File: locals.tf**
```hcl
locals {
  common_tags = merge(var.tags, {
    Environment = var.environment
    ManagedBy   = "Terraform"
  })
  
  instance_type = var.environment == "prod" ? "t3.small" : "t2.micro"
  
  instance_names = [
    for i in range(var.instance_count) : 
    "${var.environment}-instance-${i + 1}"
  ]
}
```

### Step 4: Create Provider and Data Source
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

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}
```

### Step 5: Create EC2 Instances with count
**File: ec2.tf**
```hcl
resource "aws_instance" "web" {
  count         = var.instance_count
  ami           = data.aws_ami.amazon_linux.id
  instance_type = local.instance_type

  tags = merge(local.common_tags, {
    Name = local.instance_names[count.index]
  })
}
```

### Step 6: Create Outputs with Expressions
**File: outputs.tf**
```hcl
output "instance_ids" {
  value       = aws_instance.web[*].id
  description = "All instance IDs"
}

output "instance_ips" {
  value = {
    for instance in aws_instance.web :
    instance.tags.Name => instance.public_ip
  }
  description = "Map of instance names to public IPs"
}

output "total_instances" {
  value       = length(aws_instance.web)
  description = "Total number of instances created"
}
```

### Step 7: Test Configuration
```bash
terraform validate

# Plan with variables
terraform plan -var="environment=dev" -var="instance_count=2"
```

**Expected Output:**
```
Plan: 2 to add, 0 to change, 0 to destroy

Changes to Outputs:
  + instance_ids = [
      + "i-0123456789abcdef0",
      + "i-0123456789abcdef1",
    ]
  + instance_ips = {
      + "dev-instance-1" = "54.123.45.67"
      + "dev-instance-2" = "54.123.45.68"
    }
  + total_instances = 2
```

### Step 8: Apply and Verify
```bash
terraform apply -var="environment=dev" -var="instance_count=2"
terraform output instance_ips
```

## Validation
✅ Variables with validation rules work correctly
✅ Locals compute conditional values properly
✅ count loop creates multiple resources
✅ Expressions in outputs resolve correctly
✅ All HCL syntax is valid

## Cleanup
```bash
terraform destroy -var="environment=dev" -var="instance_count=2"
```

## Common Mistakes
1. **Forgetting count.index** - Use in resource names/tags to make each unique
2. **Mixing count and for_each** - Use only one per resource
3. **String interpolation typos** - Use `${var.name}` not `$var.name`
4. **Conditional operator precedence** - Always use parentheses
5. **Forgetting splat syntax** - Use `resource[*].attribute` for lists

## Troubleshooting
| Issue | Solution |
|-------|----------|
| `Invalid resource count argument` | Ensure count is non-negative integer |
| `Error in variable validation` | Check condition logic and error_message |
| `Undefined local value` | Verify local name spelling in locals.tf |
| `Type error in function call` | Check function expects correct data type |

## Next Steps
→ Move to **03-state-and-backends** to master infrastructure state management!

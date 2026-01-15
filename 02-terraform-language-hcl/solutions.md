# Solutions: Terraform Language (HCL)

## Solution 1: String Interpolation
**File: variables.tf**
```hcl
variable "environment" {
  type    = string
  default = "dev"
}

variable "application" {
  type    = string
  default = "web"
}

variable "version" {
  type    = string
  default = "1.0"
}
```

**File: main.tf**
```hcl
locals {
  app_version = "${var.application}-${var.environment}-v${var.version}"
}

resource "aws_s3_bucket" "example" {
  bucket = local.app_version
  
  tags = {
    AppVersion = local.app_version
  }
}
```

**File: outputs.tf**
```hcl
output "app_version_tag" {
  value = local.app_version
}
```

**Explanation:** String interpolation uses `${}` syntax. Locals are helpful to compute values once instead of repeating the expression.

## Solution 2: List and Map Variables
**File: variables.tf**
```hcl
variable "availability_zones" {
  type    = list(string)
  default = ["us-east-1a", "us-east-1b", "us-east-1c"]
}

variable "environment_config" {
  type = map(string)
  default = {
    dev     = "t2.micro"
    staging = "t2.small"
    prod    = "t3.medium"
  }
}

variable "environment" {
  type    = string
  default = "dev"
}
```

**File: main.tf**
```hcl
resource "aws_instance" "example" {
  ami           = "ami-0c02fb55731490381"
  instance_type = var.environment_config[var.environment]
  availability_zone = var.availability_zones[0]
}
```

**File: outputs.tf**
```hcl
output "instance_type" {
  value = var.environment_config[var.environment]
}

output "azs_list" {
  value = var.availability_zones
}
```

**Explanation:** Maps use bracket notation for access: `map[key]`. Lists use index: `list[0]`. Both are common for environment-based configurations.

## Solution 3: Variable Validation Rules
**File: variables.tf**
```hcl
variable "tier" {
  type    = string
  default = "standard"
  
  validation {
    condition     = contains(["free", "standard", "premium"], var.tier)
    error_message = "Tier must be free, standard, or premium."
  }
}

variable "min_instances" {
  type    = number
  default = 1
  
  validation {
    condition     = var.min_instances >= 1 && var.min_instances <= 100
    error_message = "Min instances must be between 1 and 100."
  }
}
```

**Test:**
```bash
# Valid - succeeds
terraform plan -var="tier=standard"

# Invalid - fails validation
terraform plan -var="tier=invalid"
# Error: Tier must be free, standard, or premium.
```

**Explanation:** Validation blocks enforce constraints before resources are created, preventing invalid configurations.

## Solution 4: Conditional Expressions
**File: variables.tf**
```hcl
variable "instance_count" {
  type    = number
  default = 3
}

variable "environment" {
  type    = string
  default = "dev"
}
```

**File: main.tf**
```hcl
locals {
  # Conditional based on count
  instance_type = var.instance_count < 5 ? "t2.micro" : "t2.small"
  
  # Conditional based on environment
  volume_size = var.environment == "prod" ? 50 : 10
}

resource "aws_instance" "example" {
  ami           = "ami-0c02fb55731490381"
  instance_type = local.instance_type
  root_block_device {
    volume_size = local.volume_size
  }
}
```

**Test:**
```bash
terraform plan -var="instance_count=3"  # Uses t2.micro
terraform plan -var="instance_count=5"  # Uses t2.small
terraform plan -var="environment=prod"  # Volume size 50
```

**Explanation:** Ternary operator `condition ? true_val : false_val` enables dynamic configuration based on inputs.

## Solution 5: Local Values
**File: locals.tf**
```hcl
locals {
  common_tags = {
    ManagedBy = "Terraform"
    Project   = "Learning"
  }
  
  env_suffix = "${var.environment}-${formatdate("YYYY-MM-DD", timestamp())}"
  
  region_azs = {
    us-east-1 = ["us-east-1a", "us-east-1b"]
    us-west-2 = ["us-west-2a", "us-west-2b"]
  }
  
  bucket_name = "bucket-${data.aws_caller_identity.current.account_id}-${var.environment}"
  
  enable_monitoring = var.environment != "dev"
}

data "aws_caller_identity" "current" {}
```

**File: main.tf (using locals)**
```hcl
resource "aws_s3_bucket" "data" {
  bucket = local.bucket_name
  
  tags = merge(local.common_tags, {
    Environment = var.environment
  })
}

resource "aws_instance" "web" {
  tags = merge(local.common_tags, {
    Name = "web-${local.env_suffix}"
  })
}
```

**Explanation:** Locals reduce repetition and make configurations more maintainable. Compute them once, reference many times.

## Solution 6: For Loop with Lists
**File: variables.tf**
```hcl
variable "environment" {
  type    = string
  default = "dev"
}

variable "instance_count" {
  type    = number
  default = 10
}
```

**File: locals.tf**
```hcl
locals {
  instance_names = [
    for i in range(var.instance_count) : 
    "${var.environment}-instance-${i + 1}"
  ]
}
```

**File: outputs.tf**
```hcl
output "instance_names" {
  value = local.instance_names
}

output "first_instance" {
  value = local.instance_names[0]
}
```

**Test:**
```bash
terraform apply
# Output: dev-instance-1, dev-instance-2, ..., dev-instance-10
```

**Explanation:** For expressions `for i in range(n)` create lists dynamically. Start with `i + 1` to make names human-readable (1-indexed instead of 0-indexed).

## Solution 7: Create Resources with count
**File: variables.tf**
```hcl
variable "num_buckets" {
  type        = number
  default     = 3
  description = "Number of S3 buckets"
  
  validation {
    condition     = var.num_buckets > 0 && var.num_buckets <= 10
    error_message = "Must create 1-10 buckets."
  }
}

variable "environment" {
  type    = string
  default = "dev"
}
```

**File: main.tf**
```hcl
resource "aws_s3_bucket" "data" {
  count  = var.num_buckets
  bucket = "${var.environment}-bucket-${count.index}"
  
  tags = {
    Index = count.index
    Name  = "Bucket-${count.index}"
  }
}
```

**File: outputs.tf**
```hcl
output "bucket_names" {
  value = aws_s3_bucket.data[*].id
  description = "All bucket IDs (using splat syntax)"
}

output "bucket_arns" {
  value = {
    for idx, bucket in aws_s3_bucket.data :
    bucket.id => bucket.arn
  }
}
```

**Test:**
```bash
terraform plan -var="num_buckets=5"
# Plan: 5 to add (5 S3 buckets)

terraform output bucket_names
# Output: dev-bucket-0, dev-bucket-1, ..., dev-bucket-4
```

**Explanation:** `count.index` gives the loop iteration (0-indexed). Splat syntax `[*]` collects all values from count resources.

## Solution 8: For-Each with Map
**File: variables.tf**
```hcl
variable "environments" {
  type = map(string)
  default = {
    dev     = "t2.micro"
    staging = "t2.small"
    prod    = "t3.medium"
  }
  description = "Environment to instance type mapping"
}
```

**File: main.tf**
```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

resource "aws_instance" "env" {
  for_each      = var.environments
  ami           = data.aws_ami.amazon_linux.id
  instance_type = each.value
  
  tags = {
    Name        = each.key
    Environment = each.key
    InstanceType = each.value
  }
}
```

**File: outputs.tf**
```hcl
output "environment_instances" {
  value = {
    for env, instance in aws_instance.env :
    env => instance.id
  }
}
```

**Test:**
```bash
terraform plan
# Plan: 3 to add (one per environment)

terraform output environment_instances
# Output: dev = "i-123", staging = "i-456", prod = "i-789"
```

**Explanation:** `for_each` is ideal for map-based resources. Use `each.key` for map key and `each.value` for value.

## Solution 9: Conditional Resource Creation
**File: variables.tf**
```hcl
variable "create_backup" {
  type        = bool
  default     = false
  description = "Whether to create backup bucket"
}

variable "environment" {
  type    = string
  default = "dev"
}
```

**File: main.tf**
```hcl
resource "aws_s3_bucket" "backup" {
  count  = var.create_backup ? 1 : 0
  bucket = "${var.environment}-backup-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Purpose = "Backup"
  }
}

data "aws_caller_identity" "current" {}
```

**File: outputs.tf**
```hcl
output "backup_bucket_name" {
  value       = var.create_backup ? aws_s3_bucket.backup[0].id : null
  description = "Backup bucket name (null if not created)"
}

output "has_backup" {
  value = var.create_backup
}
```

**Test:**
```bash
terraform plan                              # No backup bucket
terraform plan -var="create_backup=true"    # Backup bucket created
```

**Explanation:** `count = condition ? 1 : 0` creates 0 or 1 instance. Access as `resource[0]` when exists.

## Solution 10: Complex Data Structure with Merge
**File: variables.tf**
```hcl
variable "environment" {
  type    = string
  default = "dev"
}

variable "environment_tags" {
  type = map(string)
  default = {
    dev     = "Development"
    staging = "Staging"
    prod    = "Production"
  }
}
```

**File: locals.tf**
```hcl
locals {
  base_tags = {
    ManagedBy = "Terraform"
    Project   = "Learning"
    Owner     = "DevOps"
  }
  
  env_specific_tags = {
    Environment     = var.environment_tags[var.environment]
    EnvironmentCode = var.environment
  }
  
  common_tags = merge(local.base_tags, local.env_specific_tags)
}
```

**File: main.tf**
```hcl
resource "aws_s3_bucket" "app" {
  bucket = "app-bucket-${var.environment}"
  tags   = local.common_tags
}

resource "aws_s3_bucket" "backup" {
  bucket = "backup-bucket-${var.environment}"
  tags   = local.common_tags
}

resource "aws_s3_bucket" "logs" {
  bucket = "logs-bucket-${var.environment}"
  tags   = local.common_tags
}
```

**Test:**
```bash
terraform plan
# All 3 buckets have 5 tags: ManagedBy, Project, Owner, Environment, EnvironmentCode

terraform apply
# Verify in AWS Console - each bucket has all merged tags
```

**Explanation:** `merge()` combines multiple maps. This pattern ensures consistent tagging across all resources.

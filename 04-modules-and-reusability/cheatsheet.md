# Cheatsheet: Modules and Reusability

## Module Structure

```
modules/
├── vpc/
│   ├── main.tf          # Resources
│   ├── variables.tf     # Input variables
│   ├── outputs.tf       # Output values
│   ├── README.md        # Documentation
│   └── versions.tf      # Provider requirements
├── security_group/
└── load_balancer/
```

## Module Definition (Inside Module)

| File | Purpose | Contains |
|------|---------|----------|
| main.tf | Resource definitions | `resource`, `data`, `locals` |
| variables.tf | Input parameters | `variable` blocks |
| outputs.tf | Return values | `output` blocks |
| versions.tf | Provider requirements | `terraform` block |
| README.md | Documentation | Usage, variables, outputs |

## Module Usage (Root Configuration)

| Syntax | Purpose | Example |
|--------|---------|---------|
| `module "name" { source = "path" }` | Call module | `module "vpc" { source = "./modules/vpc" }` |
| `source = "./path"` | Local module | `source = "./modules/vpc"` |
| `source = "git::url"` | Git module | `source = "git::https://github.com/user/repo"` |
| `source = "registry.terraform.io/namespace/name/provider"` | Registry module | `source = "hashicorp/consul/aws"` |
| `version = "1.0.0"` | Module version | `version = "~> 1.0"` |

## Module Input Variables

```hcl
variable "vpc_name" {
  type        = string
  default     = "default"
  description = "VPC name"
  sensitive   = false
  
  validation {
    condition     = length(var.vpc_name) > 0
    error_message = "VPC name required."
  }
}
```

## Module Output Values

```hcl
output "vpc_id" {
  value       = aws_vpc.main.id
  description = "VPC ID"
  sensitive   = false
}
```

## Referencing Module Outputs

| Syntax | Purpose | Example |
|--------|---------|---------|
| `module.name.output` | Access output | `module.vpc.vpc_id` |
| `module.name.output[0]` | Output from loop | `module.instances[0].id` |
| `module.name[*].output` | All from loop | `module.instances[*].id` |

## Module Meta-Arguments

| Argument | Purpose | Example |
|----------|---------|---------|
| `source` | Module location | `source = "./modules/vpc"` |
| `version` | Module version | `version = "1.5.0"` |
| `providers` | Provider config | `providers = { aws = aws.west }` |
| `for_each` | Loop module | `for_each = var.environments` |
| `count` | Loop module | `count = 3` |
| `depends_on` | Explicit dependency | `depends_on = [aws_iam_role.main]` |

## Module with count

```hcl
module "vpc" {
  count  = var.vpc_count
  source = "./modules/vpc"
  
  vpc_name = "vpc-${count.index}"
}

# Reference
output "vpc_ids" {
  value = module.vpc[*].vpc_id
}
```

## Module with for_each

```hcl
module "vpc" {
  for_each = var.environments
  source   = "./modules/vpc"
  
  vpc_name = "${each.key}-vpc"
}

# Reference
output "vpc_map" {
  value = {
    for env, vpc_module in module.vpc :
    env => vpc_module.vpc_id
  }
}
```

## Module Best Practices

| Practice | Example |
|----------|---------|
| Descriptive names | `security_group` not `sg` |
| Single responsibility | VPC module = VPC only |
| Sensible defaults | `instance_type = "t2.micro"` |
| Variable validation | Use `validation` block |
| Clear documentation | README with examples |
| Consistent structure | main.tf, variables.tf, outputs.tf |
| Output important values | VPC ID, security group ID |

## Common Module Patterns

### Environment-specific modules
```hcl
module "vpc_dev" {
  source = "./modules/vpc"
  environment = "dev"
}

module "vpc_prod" {
  source = "./modules/vpc"
  environment = "prod"
}
```

### Shared tags across modules
```hcl
module "vpc" {
  source = "./modules/vpc"
  tags = local.common_tags
}

module "security_group" {
  source = "./modules/security_group"
  tags = local.common_tags
}
```

### Nested modules
```hcl
module "network" {
  source = "./modules/network"  # Contains VPC module
  vpc_cidr = "10.0.0.0/16"
}
```

## Module Troubleshooting Commands

| Command | Purpose |
|---------|---------|
| `terraform get` | Download/update modules |
| `terraform validate` | Check module syntax |
| `terraform plan` | Show module resource plan |
| `terraform console` | Debug module outputs |
| `terraform state show module.name` | Show module state |

## Registry Module Sources

| Source | Format | Example |
|--------|--------|---------|
| Terraform Registry | namespace/name/provider | `terraform-aws-modules/vpc/aws` |
| Git | git::protocol | `git::https://github.com/user/repo` |
| Git with branch | git::url?ref=branch | `git::https://github.com/user/repo?ref=main` |
| Local path | ./path | `./modules/vpc` |
| S3 | s3://bucket/path | `s3://my-bucket/modules/vpc.zip` |

## Module Versioning

```hcl
# Exact version
source  = "hashicorp/consul/aws"
version = "0.1.0"

# Compatible versions
version = "~> 1.2"    # >= 1.2, < 2.0
version = ">= 1.2"    # >= 1.2
version = "1.2, 2.0"  # >= 1.2 and < 2.0
```

## Module Documentation Template

```markdown
# Module Name

Brief description of what module does.

## Usage

\`\`\`hcl
module "example" {
  source = "path/to/module"
  
  required_var = "value"
}
\`\`\`

## Variables

Required and optional variables table.

## Outputs

Output values table.

## Notes

Any special requirements or considerations.
```

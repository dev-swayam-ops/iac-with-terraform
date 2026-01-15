# Module 13: Terraform Performance and Optimization - Cheatsheet

## Plugin Cache Configuration

```bash
# Set plugin cache directory
export TF_PLUGIN_CACHE_DIR="$HOME/.terraform.d/plugin-cache"
mkdir -p $TF_PLUGIN_CACHE_DIR

# Add to ~/.terraformrc
plugin_cache_dir = "$HOME/.terraform.d/plugin-cache"
disable_checkpoint = true
```

## Terraform Performance Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `terraform init` | Initialize (uses plugin cache) | `terraform init` |
| `terraform plan -parallelism=n` | Control parallelism | `terraform plan -parallelism=20` |
| `terraform apply -refresh=false` | Skip state refresh | `terraform apply -refresh=false` |
| `terraform apply -compact-warnings` | Reduce log output | `terraform apply -compact-warnings` |
| `TF_LOG=DEBUG` | Enable debug logging | `TF_LOG=DEBUG terraform plan` |

## Performance Measurement Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `time terraform init` | Measure init time | `time terraform init` |
| `time terraform plan` | Measure plan time | `time terraform plan` |
| `time terraform apply` | Measure apply time | `time terraform apply` |
| `terraform state list` | List all resources | `terraform state list \| wc -l` |
| `du -h terraform.tfstate` | Check state size | `du -h terraform.tfstate` |

## Provider Configuration Optimization

```hcl
provider "aws" {
  region = var.aws_region

  # Retry configuration
  http_retry_max_attempts = 5
  http_retry_timeout      = 5

  # Skip unnecessary validation
  skip_credentials_validation = false  # true only for dev
  skip_region_validation      = true
  skip_requesting_account_id  = true

  # Connection pooling
  default_tags {
    tags = local.common_tags
  }
}
```

## Parallelism Tuning

| Level | Resources/Second | Use Case |
|-------|------------------|----------|
| 5 | 0.5 | Conservative, API-limited services |
| 10 | 1.0 | Default, balanced |
| 15 | 1.5 | High-performance, few dependencies |
| 20+ | 2.0+ | Risk of API rate limits |

```bash
# Test optimal parallelism
for p in 5 10 15 20; do
  time terraform apply -parallelism=$p -auto-approve
done
```

## State Optimization Techniques

| Technique | Command | Benefit |
|-----------|---------|---------|
| Remote state | Backend: S3 | Team safety, locking |
| State caching | Terraform Cloud | Faster operations |
| Workspace splitting | terraform workspace | Reduced state size |
| Resource targeting | -target=resource | Faster deployment |

```bash
# Remote state configuration
terraform {
  backend "s3" {
    bucket         = "state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "locks"
  }
}

# Terraform Cloud caching
terraform {
  cloud {
    organization = "my-org"
    workspaces {
      name = "production"
    }
  }
}
```

## Debug and Analysis Commands

```bash
# Enable debug logging
export TF_LOG=DEBUG
terraform plan > terraform-debug.log

# Parse for timing information
grep -E "elapsed|duration|took" terraform-debug.log

# Analyze state file size
terraform state list | wc -l
du -h .terraform.tfstate

# Monitor during apply
terraform apply -input=false -no-color | tee apply.log
```

## Optimization Checklist

```bash
# 1. Plugin caching
[ ] Configure TF_PLUGIN_CACHE_DIR

# 2. Provider optimization  
[ ] Set skip_*_validation for non-prod
[ ] Configure http_retry parameters
[ ] Use default_tags

# 3. Parallelism tuning
[ ] Test different parallelism levels
[ ] Monitor for API rate limits
[ ] Set optimal value

# 4. State optimization
[ ] Use remote state (S3/Terraform Cloud)
[ ] Enable state caching
[ ] Monitor state file size
[ ] Consider workspace splitting

# 5. Module optimization
[ ] Break large modules into smaller ones
[ ] Remove unnecessary dependencies
[ ] Reuse modules across projects
```

## Performance Benchmarking Template

```bash
#!/bin/bash
# benchmark.sh

echo "=== Terraform Performance Benchmark ===" > results.txt

for operation in init plan apply; do
  echo -e "\n[$operation]" >> results.txt
  
  case $operation in
    init)
      time terraform init 2>&1 >> results.txt
      ;;
    plan)
      time terraform plan -out=tfplan 2>&1 >> results.txt
      ;;
    apply)
      time terraform apply tfplan 2>&1 >> results.txt
      ;;
  esac
done

cat results.txt
```

## Network Optimization

| Setting | Default | Optimized | Impact |
|---------|---------|-----------|--------|
| Timeout | 120s | 60s | Faster failure detection |
| Retries | 3 | 5 | Better handling of transients |
| Connection pool | Auto | 10 | Reduced latency |

```hcl
# Network-optimized provider
provider "aws" {
  assume_role_with_web_identity {
    role_arn            = var.role_arn
    web_identity_token = file(var.web_identity_token_file)
  }

  # Connection optimization
  http_retry_max_attempts = 5
  http_retry_timeout      = 5

  # Region-specific optimization
  endpoints {
    s3 = "https://s3-accelerate.amazonaws.com"
  }
}
```

## Common Performance Issues & Solutions

| Problem | Cause | Solution |
|---------|-------|----------|
| Slow init | Plugin download | Enable plugin caching |
| Slow plan | State refresh | Use -refresh=false |
| Slow apply | Low parallelism | Increase to 15-20 |
| API rate limits | Too much parallelism | Reduce parallelism |
| Large state | Too many resources | Split state/workspaces |
| Memory issues | Large providers | Use -compact-warnings |

## Terraform Cloud Features for Performance

| Feature | Benefit | Configuration |
|---------|---------|---------------|
| State caching | 50% faster plans | Automatic |
| Run history | Performance tracking | Dashboard |
| Cost estimation | Pre-deploy cost check | Runs tab |
| VCS integration | Automatic runs | Settings |

## Performance Optimization Priority

1. **Enable plugin cache** (90% init improvement)
2. **Use remote state** (50% plan improvement)
3. **Optimize parallelism** (30% apply improvement)
4. **Split large state** (40% state improvement)
5. **Minimize validation** (20% init improvement)

## Expected Improvements

```
Before optimization:
- Init: 45s
- Plan: 18s
- Apply: 30s
- Total: 93s

After optimization:
- Init: 3s (93% faster)
- Plan: 8s (55% faster)
- Apply: 15s (50% faster)
- Total: 26s (72% overall improvement)
```

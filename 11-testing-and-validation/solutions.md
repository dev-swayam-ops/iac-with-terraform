# Module 11: Testing and Validation - Solutions

## Exercise 1: Run Terraform Format Check

**Solution**:
```bash
# Check current formatting
terraform fmt -check -recursive

# Expected output if issues exist:
# main.tf
# variables.tf

# Auto-fix formatting
terraform fmt -recursive

# Verify no issues remain
terraform fmt -check -recursive
# No output = all files properly formatted
```

**Explanation**: `fmt -check` identifies formatting issues without modifying files. `-recursive` checks all HCL files in directory tree.

---

## Exercise 2: Validate Terraform Configuration

**Solution**:
```bash
# Initialize without backend (offline)
terraform init -backend=false

# Validate syntax and structure
terraform validate

# Expected output on success:
# Success! The configuration is valid.

# Test with broken code
echo 'resource "aws_instance" "invalid {' >> main.tf
terraform validate
# Error: Incorrect attribute definition

# Fix the file
terraform fmt -recursive
```

**Explanation**: Offline validation checks HCL syntax and required arguments without AWS calls.

---

## Exercise 3: Install and Configure TFLint

**Solution**:
```bash
# Install TFLint (Linux/macOS)
curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash

# Windows with Chocolatey
choco install tflint

# Verify installation
tflint --version
# TFLint version 0.48.0

# Initialize plugins
tflint --init
# Installing plugin from registry.terraform.io/terraform-linters/aws/0.29.0

# Run linter
tflint --format compact
```

**Explanation**: TFLint downloads rule plugins and checks Terraform code against them.

---

## Exercise 4: Create Custom Security Policy

**Solution**:
```hcl
# .tflint.hcl
plugin "aws" {
  enabled = true
  version = "0.29.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}

rule "terraform_deprecated_interpolation" {
  enabled = true
}

rule "terraform_unused_required_providers" {
  enabled = true
}

rule "terraform_unused_declarations" {
  enabled = true
}

rule "aws_instance_invalid_type" {
  enabled = true
}

rule "aws_instance_missing_security_group" {
  enabled = true
}

# Disable rules that don't apply
rule "aws_resource_missing_tags" {
  enabled = false
}

rule "aws_elasticache_cluster_multi_az" {
  enabled = false  # Not needed for dev environment
}
```

```bash
# Run with custom config
tflint --config .tflint.hcl

# Generate JSON output
tflint --format json > tflint-report.json
```

**Explanation**: Configuration enables AWS-specific rules and disables inapplicable ones for project context.

---

## Exercise 5: Install and Run Checkov

**Solution**:
```bash
# Install Checkov
pip install checkov

# Verify installation
checkov --version
# checkov 1.1523.0

# Run basic scan
checkov -d . --framework terraform

# Expected output:
# Passed checks: 45
# Failed checks: 3
# Skipped checks: 0

# View specific failures
checkov -d . --framework terraform --check CKV_AWS_1

# Generate JSON report
checkov -d . --framework terraform -o json > report.json
```

**Explanation**: Checkov identifies security issues like hardcoded credentials, missing encryption, and insecure defaults.

---

## Exercise 6: Create Custom Security Policy

**Solution**:
```yaml
# .checkov.yaml
quiet: false
framework:
  - terraform
checks:
  - CKV_AWS_2  # EBS encryption
  - CKV_AWS_18 # Ensure S3 encryption enabled
skip_checks:
  - CKV_AWS_111  # Suppress if not applicable
soft_fail:
  - CKV_AWS_116  # Warning only, don't fail
```

```python
# custom_checks/require_environment_tag.py
from checkov.common.checks.base_check_registry import BaseCheckRegistry
from checkov.terraform.checks.resource.registry import Registry

class EnvironmentTagCheck(BaseCheckRegistry):
    def __init__(self):
        name = "Ensure all resources have environment tag"
        id = "CKV_CUSTOM_1"
        supported_resources = ['aws_instance', 'aws_rds_instance']
        categories = ['general']
        super().__init__(name=name, id=id)

    def scan_resource_conf(self, conf):
        if 'tags' in conf:
            tags = conf['tags'][0]
            if isinstance(tags, dict) and 'environment' in tags:
                return CheckResult.passed
        return CheckResult.failed

check = EnvironmentTagCheck()
Registry().register(check)
```

```bash
# Run with custom check
checkov -d . --external-checks custom_checks
```

**Explanation**: Suppression file documents why checks are disabled. Custom checks enforce project-specific rules.

---

## Exercise 7: Set Up Terratest Framework

**Solution**:
```bash
# Create test directory
mkdir -p test

# Initialize Go module
cd test
go mod init github.com/example/terraform-test

# Add Terratest dependency
go get github.com/gruntwork-io/terratest/modules/terraform
go get github.com/stretchr/testify/assert
```

```go
// test/main_test.go
package test

import (
  "testing"
  "github.com/gruntwork-io/terratest/modules/terraform"
  "github.com/stretchr/testify/assert"
)

func TestTerraformInit(t *testing.T) {
  t.Parallel()

  terraformOptions := &terraform.Options{
    TerraformDir: "../",
  }

  terraform.Init(t, terraformOptions)
  // Init succeeds without errors
}
```

```bash
# Run test
cd test
go test -v -timeout 10m

# Expected output:
# --- PASS: TestTerraformInit (5.23s)
# PASS
```

**Explanation**: Terratest framework provides Go testing capabilities for infrastructure.

---

## Exercise 8: Write Module Tests

**Solution**:
```go
// test/vpc_module_test.go
package test

import (
  "testing"
  "github.com/gruntwork-io/terratest/modules/terraform"
  "github.com/stretchr/testify/assert"
)

func TestVPCModule(t *testing.T) {
  t.Parallel()

  terraformOptions := &terraform.Options{
    TerraformDir: "../",
    Vars: map[string]interface{}{
      "vpc_cidr": "10.0.0.0/16",
      "environment": "test",
    },
  }

  defer terraform.Destroy(t, terraformOptions)

  terraform.InitAndApply(t, terraformOptions)

  // Test VPC CIDR
  vpcId := terraform.Output(t, terraformOptions, "vpc_id")
  assert.NotEmpty(t, vpcId)

  // Test subnet count
  subnetCount := terraform.Output(t, terraformOptions, "subnet_count")
  assert.Equal(t, subnetCount, "4")

  // Test availability zones
  azs := terraform.Output(t, terraformOptions, "availability_zones")
  assert.Contains(t, azs, "us-east-1a")
}
```

```bash
# Run module test
cd test
go test -v -timeout 15m -run TestVPCModule
```

**Explanation**: Tests verify module creates expected resources and outputs with different configurations.

---

## Exercise 9: Implement Test Coverage Reporting

**Solution**:
```bash
# Create test matrix script
cat > test/test_matrix.sh << 'EOF'
#!/bin/bash

CONFIGS=("dev" "staging" "prod")
COVERAGE=0
TOTAL=0

for config in "${CONFIGS[@]}"; do
  echo "Testing $config configuration..."
  go test -v -timeout 15m -run "Test.*$config" 2>&1 | tee "results-$config.txt"
  PASSED=$?
  ((TOTAL++))
  if [ $PASSED -eq 0 ]; then
    ((COVERAGE++))
  fi
done

echo "Test Coverage: $COVERAGE/$TOTAL configurations"
EOF

chmod +x test/test_matrix.sh
./test/test_matrix.sh
```

```bash
# Generate coverage report
go test ./... -coverprofile=coverage.out
go tool cover -html=coverage.out -o coverage.html

# View report
open coverage.html  # macOS
# or xdg-open coverage.html  # Linux
```

**Explanation**: Coverage tracking identifies which resources are tested across different scenarios.

---

## Exercise 10: Create Comprehensive Validation Pipeline

**Solution**:
```bash
#!/bin/bash
# validate.sh

set -e  # Exit on error

echo "=== Terraform Format Check ==="
terraform fmt -check -recursive

echo "=== Terraform Validation ==="
terraform init -backend=false
terraform validate

echo "=== TFLint ==="
tflint --format compact

echo "=== Security Scanning (Checkov) ==="
checkov -d . --framework terraform --quiet

echo "=== Running Tests ==="
cd test
go test -v -timeout 20m
cd ..

echo "=== All validations passed! ==="
```

```bash
# Make executable
chmod +x validate.sh

# Run all validations
./validate.sh

# Run in CI/CD
# Add to GitHub Actions:
# - name: Run Validation
#   run: ./validate.sh
```

**Explanation**: Single command runs complete validation suite. Easily integrated into CI/CD pipelines.

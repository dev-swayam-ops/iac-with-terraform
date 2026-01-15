# Module 11: Testing and Validation

## What You'll Learn
- **Terraform Validate**: Checking configuration syntax and structure
- **Terraform Format**: Enforcing code style and consistency
- **Terraform Lint**: Detecting code quality issues (TFLint)
- **Security Scanning**: Finding vulnerabilities with Checkov or Snyk
- **Unit Testing**: Testing modules with Terratest (Go-based)
- **Integration Testing**: Testing infrastructure after deployment
- **Policy as Code**: Enforcing rules with Sentinel or OPA
- **Coverage Analysis**: Measuring test coverage of infrastructure code

## Prerequisites
- Completed modules 00-09 (practical Terraform experience)
- Understanding of testing concepts
- Terraform v1.5.0+ installed
- Go 1.19+ installed (for Terratest)
- Basic knowledge of testing frameworks

## Key Concepts

### Terraform Validate
- Syntax checking for HCL files
- Structural validation of configurations
- Does NOT check against actual AWS (offline)

### TFLint
- Advanced linter for Terraform code
- Detects AWS-specific issues and best practices
- Customizable rules via configuration

### Security Scanning
- Identifies hardcoded credentials and vulnerable patterns
- Checks for insecure default configurations
- Examples: Checkov, Snyk, Trivy

### Policy as Code
- Enforce organizational standards automatically
- Sentinel: HashiCorp's policy language
- OPA/Rego: Open Policy Agent (multi-cloud)

### Terratest
- Go testing framework for infrastructure
- Tests actual infrastructure deployment
- Verifies outputs and behavior

## Hands-on Lab: Validate and Test Terraform Code

### Step 1: Enable Terraform Format Checking
```bash
# Check formatting
terraform fmt -check -recursive

# Auto-fix formatting
terraform fmt -recursive

# Validate syntax
terraform validate
```

### Step 2: Install and Configure TFLint
```bash
# Install TFLint (macOS/Linux)
curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash

# Install on Windows with Chocolatey
choco install tflint

# Initialize TFLint
tflint --init

# Run TFLint
tflint --format compact
```

### Step 3: Create TFLint Configuration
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
```

### Step 4: Security Scanning with Checkov
```bash
# Install Checkov
pip install checkov

# Scan Terraform code
checkov -d . --framework terraform

# Scan with specific checks
checkov -d . --check CKV_AWS_1,CKV_AWS_2

# Generate report
checkov -d . --framework terraform -o json > report.json
```

### Step 5: Create Basic Terratest
```go
// test/main_test.go
package test

import (
  "testing"
  "github.com/gruntwork-io/terratest/modules/terraform"
  "github.com/stretchr/testify/assert"
)

func TestTerraformExample(t *testing.T) {
  t.Parallel()

  terraformOptions := &terraform.Options{
    TerraformDir: "../",
  }

  defer terraform.Destroy(t, terraformOptions)

  terraform.InitAndApply(t, terraformOptions)

  output := terraform.Output(t, terraformOptions, "instance_id")
  assert.NotEmpty(t, output)
}
```

### Step 6: Run Comprehensive Validation
```bash
# Format check
terraform fmt -check -recursive

# Syntax validation
terraform validate

# TFLint
tflint

# Security scan
checkov -d . --framework terraform

# Terratest (if configured)
cd test
go test -v -timeout 30m
```

## Validation
```bash
# All checks passed indicators:
✓ terraform fmt shows no changes
✓ terraform validate runs without errors
✓ tflint shows no failures
✓ checkov shows no failed checks
✓ All tests pass

# Check output
go test -v ./test
# Expected: PASS
```

## Cleanup
```bash
# Remove test files
rm -rf test/

# Remove TFLint config
rm .tflint.hcl

# Uninstall tools
pip uninstall checkov -y
brew uninstall tflint  # macOS
```

## Common Mistakes
1. **Skipping Validation**: Not running validate before commits
2. **Ignoring TFLint Results**: Disabling rules instead of fixing issues
3. **No Security Scanning**: Missing credential and vulnerability checks
4. **Incomplete Tests**: Testing only success paths, not error cases
5. **Policy Conflicts**: Creating policies that contradict business needs
6. **No Coverage Tracking**: Unknown which infrastructure is tested

## Troubleshooting

| Issue | Solution |
|-------|----------|
| TFLint fails to initialize | Download plugins with `tflint --init` |
| Checkov reports false positives | Create suppression file (.checkov.yaml) |
| Terratest timeout | Increase timeout, optimize infrastructure |
| Policy violations in valid configs | Review policy rules, adjust as needed |
| Conflicting linter rules | Disable conflicting rules, document why |

## Next Steps
- Integrate testing into CI/CD pipeline (Module 10)
- Implement policy as code for compliance
- Set up automated security scanning
- Create module-specific test suites

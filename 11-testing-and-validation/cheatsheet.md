# Module 11: Testing and Validation - Cheatsheet

## Terraform Validation Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `terraform init` | Initialize backend/plugins | `terraform init -backend=false` |
| `terraform validate` | Check syntax and structure | `terraform validate` |
| `terraform fmt` | Format code consistently | `terraform fmt -recursive` |
| `terraform fmt -check` | Check formatting without changes | `terraform fmt -check -recursive` |
| `terraform console` | Interactive evaluation | `terraform console` |

## TFLint Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `tflint --init` | Download rule plugins | `tflint --init` |
| `tflint` | Run linter with config | `tflint` |
| `tflint --format compact` | Compact output format | `tflint --format compact` |
| `tflint --format json` | JSON output format | `tflint --format json` |
| `tflint --enable-rule` | Override disabled rule | `tflint --enable-rule aws_instance_invalid_type` |
| `tflint --disable-rule` | Disable specific rule | `tflint --disable-rule terraform_unused_declarations` |

## Checkov Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `checkov -d .` | Scan directory | `checkov -d . --framework terraform` |
| `checkov --check` | Run specific check | `checkov -d . --check CKV_AWS_1` |
| `checkov -o json` | JSON output | `checkov -d . -o json > report.json` |
| `checkov -o sarif` | SARIF output | `checkov -d . -o sarif` |
| `checkov --skip-check` | Skip specific check | `checkov -d . --skip-check CKV_AWS_111` |
| `checkov --external-checks` | Use custom checks | `checkov -d . --external-checks ./checks` |

## Terratest Go Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `go mod init` | Initialize module | `go mod init github.com/example/tests` |
| `go get` | Add dependency | `go get github.com/gruntwork-io/terratest/...` |
| `go test` | Run tests | `go test -v -timeout 30m` |
| `go test -run` | Run specific test | `go test -run TestVPC` |
| `go test -parallel` | Parallel execution | `go test -parallel 4` |
| `go test -cover` | Coverage analysis | `go test -cover ./...` |
| `go test -timeout` | Set timeout | `go test -timeout 60m` |

## TFLint Configuration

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
```

## Checkov Configuration

```yaml
# .checkov.yaml
quiet: false
framework: [terraform]

checks:
  - CKV_AWS_1   # EBS encryption
  - CKV_AWS_2   # ELB HTTPS
  - CKV_AWS_18  # S3 encryption

skip_checks:
  - CKV_AWS_111  # Skip non-applicable
  
soft_fail:
  - CKV_AWS_116  # Warn only

```

## Validation Pipeline Commands

```bash
# Complete validation
terraform fmt -check -recursive && \
  terraform init -backend=false && \
  terraform validate && \
  tflint && \
  checkov -d .

# With Terratest
cd test && go test -v -timeout 20m && cd ..

# Generate reports
terraform validate 2>&1 | tee validate.log
tflint --format json > tflint.json
checkov -d . -o json > checkov.json
```

## Terratest Basic Structure

```go
// test/main_test.go
package test

import (
  "testing"
  "github.com/gruntwork-io/terratest/modules/terraform"
  "github.com/stretchr/testify/assert"
)

func TestExample(t *testing.T) {
  t.Parallel()

  options := &terraform.Options{
    TerraformDir: "../",
  }

  defer terraform.Destroy(t, options)

  terraform.InitAndApply(t, options)

  output := terraform.Output(t, options, "resource_id")
  assert.NotEmpty(t, output)
}
```

## Common Assert Methods

| Method | Purpose | Example |
|--------|---------|---------|
| `assert.NotEmpty()` | Check non-empty | `assert.NotEmpty(t, value)` |
| `assert.Equal()` | Check equality | `assert.Equal(t, expected, actual)` |
| `assert.Contains()` | Check substring | `assert.Contains(t, text, substring)` |
| `assert.True()` | Check boolean true | `assert.True(t, condition)` |
| `assert.NoError()` | Check no error | `assert.NoError(t, err)` |

## Output Verification

```go
// Get single output
value := terraform.Output(t, options, "output_name")

// Get all outputs
outputs := terraform.OutputAll(t, options)

// Parse output as JSON
json := terraform.OutputJson(t, options, "output_name")

// Get map output
mapOutput := terraform.OutputMap(t, options, "map_output")
```

## Coverage Analysis Commands

```bash
# Generate coverage profile
go test ./... -coverprofile=coverage.out

# View coverage percentage
go tool cover -func=coverage.out

# Generate HTML report
go tool cover -html=coverage.out -o coverage.html

# Coverage threshold check
go test ./... -cover | grep coverage: | awk '{
  cov = substr($NF, 1, length($NF)-1)
  if (cov < 80) exit 1
}'
```

## Testing Best Practices

| Practice | Command |
|----------|---------|
| Run tests in parallel | `go test -parallel 4 ./...` |
| Set reasonable timeout | `go test -timeout 20m` |
| Clean up resources | `defer terraform.Destroy(t, options)` |
| Test multiple scenarios | Create test matrix |
| Verify outputs | Use assert statements |
| Check for errors | `assert.NoError(t, err)` |

## Security Scanning Checks

| Check | Framework | Description |
|-------|-----------|-------------|
| CKV_AWS_1 | Checkov | EBS volume encrypted |
| CKV_AWS_2 | Checkov | ELB listening HTTPS |
| CKV_AWS_18 | Checkov | S3 encryption enabled |
| CKV_AWS_40 | Checkov | IAM policy wide access |
| aws_instance_invalid_type | TFLint | Invalid instance type |
| aws_resource_missing_tags | TFLint | Missing resource tags |

## Linting Rules Reference

| Rule | Category | Severity |
|------|----------|----------|
| terraform_deprecated_interpolation | Syntax | Warning |
| terraform_unused_declarations | Code Quality | Warning |
| terraform_unused_required_providers | Code Quality | Notice |
| terraform_comment_syntax | Syntax | Warning |
| aws_instance_invalid_type | AWS | Error |
| aws_instance_missing_security_group | Security | Error |

## Test Matrix Pattern

```bash
#!/bin/bash
for env in dev staging prod; do
  for version in 1.4 1.5; do
    TF_VERSION=$version go test -run $env ./...
  done
done
```

## Failure Scenarios

| Scenario | Cause | Fix |
|----------|-------|-----|
| Validation fails | Syntax error | Run `terraform fmt` |
| TFLint errors | Code quality issues | Review and fix rules |
| Checkov failures | Security issues | Fix configurations |
| Test timeout | Slow infrastructure | Increase timeout |
| Parse error | Invalid JSON | Check Terraform output format |

## Integration Points

```yaml
# GitHub Actions integration
- name: Validate
  run: terraform fmt -check && terraform validate && tflint

- name: Security Scan
  run: checkov -d . --framework terraform

- name: Tests
  run: cd test && go test -v -timeout 30m
```

## Useful Tools

| Tool | Purpose | Install |
|------|---------|---------|
| TFLint | Code linting | `brew install tflint` |
| Checkov | Security scan | `pip install checkov` |
| Terratest | Testing | `go get github.com/gruntwork-io/terratest` |
| Terraform | Core | `brew install terraform` |
| Go | Testing runtime | `brew install go` |

## Performance Tips

1. **Parallel Tests**: Use `-parallel` flag
2. **Timeout**: Set appropriate `-timeout` values
3. **Caching**: Cache dependencies in CI/CD
4. **Cleanup**: Use `defer terraform.Destroy()` always
5. **Isolation**: Each test should be independent
6. **Logging**: Use `t.Logf()` for debugging

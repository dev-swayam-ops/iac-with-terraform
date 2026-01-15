# Module 10: Terraform CI/CD - Cheatsheet

## GitHub Actions Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `gh workflow list` | List all workflows | `gh workflow list` |
| `gh workflow run` | Trigger workflow manually | `gh workflow run terraform.yml` |
| `gh workflow view` | View workflow details | `gh workflow view terraform.yml` |
| `gh secret set` | Create repository secret | `gh secret set AWS_ACCESS_KEY_ID` |
| `gh secret list` | List all secrets | `gh secret list` |

## AWS CLI Commands for CI/CD

| Command | Purpose | Example |
|---------|---------|---------|
| `aws s3 ls` | List S3 buckets | `aws s3 ls s3://terraform-state/` |
| `aws s3api head-object` | Check S3 object | `aws s3api head-object --bucket bucket --key key` |
| `aws dynamodb scan` | View DynamoDB items | `aws dynamodb scan --table-name locks` |
| `aws dynamodb delete-item` | Remove lock | `aws dynamodb delete-item --table-name locks --key ...` |
| `aws sts get-caller-identity` | Verify credentials | `aws sts get-caller-identity` |

## Terraform CLI Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `terraform init` | Initialize Terraform | `terraform init` |
| `terraform plan` | Generate execution plan | `terraform plan -out=tfplan` |
| `terraform apply` | Apply changes | `terraform apply tfplan` |
| `terraform destroy` | Destroy infrastructure | `terraform destroy -auto-approve` |
| `terraform fmt` | Format code | `terraform fmt -recursive` |
| `terraform validate` | Validate syntax | `terraform validate` |

## GitHub Actions Workflow Syntax

```yaml
name: Workflow Name

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM

env:
  VARIABLE: value

jobs:
  job_name:
    runs-on: ubuntu-latest
    if: condition
    environment: production  # Protected environment
    
    steps:
      - uses: actions/checkout@v3
      - name: Step name
        run: command
        env:
          VAR: ${{ secrets.SECRET_NAME }}
```

## Secrets Configuration

```yaml
# Access in workflow
${{ secrets.AWS_ACCESS_KEY_ID }}
${{ secrets.AWS_SECRET_ACCESS_KEY }}
${{ secrets.GITHUB_TOKEN }}  # Auto-provided
```

## Common Workflow Patterns

### Matrix Strategy (Multiple Configs)
```yaml
strategy:
  matrix:
    environment: [dev, staging, prod]
    tf-version: [1.4.0, 1.5.0]

steps:
  - run: terraform version ${{ matrix.tf-version }}
```

### Conditional Execution
```yaml
if: github.ref == 'refs/heads/main'
if: github.event_name == 'push'
if: success()  # Previous step succeeded
if: failure()  # Previous step failed
```

### Status Checks
```yaml
steps:
  - name: Check Status
    if: success()
    run: echo "All checks passed"
    
  - name: Notify Failure
    if: failure()
    run: echo "Pipeline failed"
```

## Context Variables

| Variable | Value | Example |
|----------|-------|---------|
| `github.ref` | Git reference | `refs/heads/main` |
| `github.event_name` | Event type | `push`, `pull_request` |
| `github.actor` | Username | `username` |
| `github.run_id` | Run ID | `123456789` |
| `github.run_number` | Run number | `42` |

## Artifact Handling

```yaml
# Upload artifact
- uses: actions/upload-artifact@v3
  with:
    name: artifact-name
    path: path/to/file

# Download artifact
- uses: actions/download-artifact@v3
  with:
    name: artifact-name
    path: destination/

# Retention (default: 90 days)
- uses: actions/upload-artifact@v3
  with:
    retention-days: 5
```

## Environment Protection Rules

```yaml
environment:
  name: production
  # Requires approval before deployment
  protection_rules:
    - type: required_reviewers
      users: [user1, user2]
      teams: [platform-team]
```

## Terraform Backend Configuration

```hcl
terraform {
  backend "s3" {
    bucket         = "state-bucket"
    key            = "env/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "locks"
  }
}
```

## S3 Backend Commands

| Command | Purpose |
|---------|---------|
| `aws s3 cp` | Copy state file |
| `aws s3api get-object-version` | Get state version |
| `aws s3api list-object-versions` | List state history |
| `aws s3api put-bucket-versioning` | Enable versioning |

## DynamoDB Lock Operations

```bash
# View current locks
aws dynamodb scan \
  --table-name terraform-locks \
  --region us-east-1

# Remove stuck lock
aws dynamodb delete-item \
  --table-name terraform-locks \
  --key '{"LockID": {"S": "prod/terraform.tfstate"}}' \
  --region us-east-1

# Get lock details
aws dynamodb get-item \
  --table-name terraform-locks \
  --key '{"LockID": {"S": "prod/terraform.tfstate"}}'
```

## Infracost Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `infracost breakdown` | Show cost estimate | `infracost breakdown --path .` |
| `infracost diff` | Compare costs | `infracost diff --path tfplan` |
| `infracost comment` | Post to PR | `infracost comment --path .` |

## Cost Estimation Workflow

```yaml
- name: Run Infracost
  run: |
    infracost breakdown --path . --format json > costs.json
    infracost diff --path . --compare-to baseline.json

- name: Parse Cost Output
  run: |
    COST=$(cat costs.json | jq '.totalMonthlyCost')
    echo "Monthly cost: $COST"
```

## Common Failure Scenarios

| Issue | Cause | Solution |
|-------|-------|----------|
| Authentication failed | Invalid AWS credentials | Check secrets configuration |
| State lock timeout | Stuck lock in DynamoDB | Remove lock manually |
| Plan divergence | Drift in infrastructure | Run `terraform refresh` locally |
| Approval timeout | Pending human review | Check environment settings |
| Rate limiting | Too many API calls | Implement retry logic |

## Best Practices

1. **Secrets Management**: Use GitHub Secrets, never hardcode credentials
2. **State Locking**: Always enable DynamoDB locks for team safety
3. **Approval Gates**: Require reviews before production deployments
4. **Cost Monitoring**: Check Infracost before applying
5. **Plan Review**: Always review plan output before applying
6. **Logging**: Keep comprehensive logs for audit trails
7. **Notifications**: Alert teams of deployment status
8. **Rollback Plan**: Document and test disaster recovery

## Useful GitHub Actions

```yaml
# Checkout code
- uses: actions/checkout@v3

# Setup Terraform
- uses: hashicorp/setup-terraform@v2
  with:
    terraform_version: 1.5.0

# Configure AWS
- uses: aws-actions/configure-aws-credentials@v2
  with:
    role-to-assume: arn:aws:iam::ACCOUNT:role/ROLE

# Comment on PR
- uses: actions/github-script@v6
  with:
    script: |
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: 'Plan output here'
      })

# Send Slack notification
- uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    text: 'Deployment completed'
```

# Module 10: Terraform CI/CD

## What You'll Learn
- **CI/CD Fundamentals**: Understanding continuous integration and deployment for Terraform
- **GitHub Actions**: Automating Terraform workflows with GitHub Actions
- **Pipeline Stages**: Plan, validate, apply, and destroy stages
- **Environment Promotion**: Deploying to multiple environments (dev, staging, prod)
- **State Management**: Securing and managing Terraform state in CI/CD
- **Approval Workflows**: Implementing manual approvals before production deployments
- **Cost Estimation**: Automated cost analysis before infrastructure changes

## Prerequisites
- Completed modules 00-09 (especially modules 06-09 for practical resources)
- Git repository with Terraform code (GitHub, GitLab, etc.)
- AWS credentials configured for CI/CD service
- Understanding of GitHub Actions or equivalent CI/CD platform
- Terraform v1.5.0+ installed locally

## Key Concepts

### CI/CD Pipeline
- Automated workflow triggered by code changes
- Validates, plans, and applies Terraform configurations
- Reduces manual errors and improves consistency

### GitHub Actions
- GitHub's built-in CI/CD platform
- Workflows defined in `.github/workflows/` directory
- Free for public repositories and GitHub-hosted runners

### State Locking
- Prevents concurrent modifications to infrastructure
- DynamoDB used for state locking with S3 backend
- Essential for team environments

### Manual Approvals
- Required step before applying to production
- Team members review plan output
- Prevents accidental infrastructure changes

### Cost Estimation
- Tools like Infracost estimate infrastructure costs
- Prevents budget surprises from infrastructure changes
- Integrated into pull request reviews

## Hands-on Lab: Create GitHub Actions Workflow

### Step 1: Set Up S3 Backend with State Locking
```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "terraform-state-bucket"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

### Step 2: Create GitHub Actions Workflow
```yaml
# .github/workflows/terraform.yml
name: Terraform CI/CD

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

env:
  TF_VERSION: "1.5.0"
  AWS_REGION: "us-east-1"

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Terraform Format Check
        run: terraform fmt -check -recursive

      - name: Terraform Init
        run: terraform init -backend=false

      - name: Terraform Validate
        run: terraform validate

  plan:
    runs-on: ubuntu-latest
    needs: validate
    steps:
      - uses: actions/checkout@v3

      - uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Terraform Init
        run: terraform init

      - name: Terraform Plan
        run: terraform plan -out=tfplan

      - name: Upload Plan
        uses: actions/upload-artifact@v3
        with:
          name: tfplan
          path: tfplan

  apply:
    runs-on: ubuntu-latest
    needs: plan
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    steps:
      - uses: actions/checkout@v3

      - uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Download Plan
        uses: actions/download-artifact@v3
        with:
          name: tfplan

      - name: Terraform Init
        run: terraform init

      - name: Terraform Apply
        run: terraform apply -auto-approve tfplan
```

### Step 3: Add GitHub Secrets
```bash
# Set AWS credentials in GitHub repository settings
Settings → Secrets and variables → Actions → New repository secret

Name: AWS_ACCESS_KEY_ID
Value: <your-access-key>

Name: AWS_SECRET_ACCESS_KEY
Value: <your-secret-key>
```

### Step 4: Test the Pipeline
```bash
# Create a feature branch
git checkout -b feature/test-workflow

# Make a change to infrastructure
# Update a variable or resource

# Push and create a pull request
git push origin feature/test-workflow

# GitHub Actions will automatically:
# 1. Run validate job
# 2. Run plan job
# 3. Show plan output in PR comments
# 4. Wait for approval if merging to main
```

### Step 5: Verify Pipeline Execution
```bash
# View workflow runs in GitHub Actions
GitHub → Actions → Terraform CI/CD

# Check job details
Click on workflow run → View logs

# Expected output:
# ✓ Format check passed
# ✓ Validation passed
# ✓ Plan generated successfully
# ✓ Apply executed (on main branch push)
```

## Validation
```bash
# Check workflow status in GitHub
git log --oneline  # See commits with CI badges

# Verify state file in S3
aws s3 ls s3://terraform-state-bucket/prod/
aws s3api head-object --bucket terraform-state-bucket --key prod/terraform.tfstate

# Check state locks (DynamoDB)
aws dynamodb scan --table-name terraform-locks --region us-east-1
```

## Cleanup
```bash
# Remove workflow
rm .github/workflows/terraform.yml
git add .github/workflows/terraform.yml
git commit -m "Remove Terraform workflow"

# Clean up S3 state
aws s3 rm s3://terraform-state-bucket/prod/ --recursive

# Clean up DynamoDB table
aws dynamodb delete-table --table-name terraform-locks --region us-east-1
```

## Common Mistakes
1. **Hardcoded Credentials**: Storing AWS keys in code or workflow files
2. **Missing State Locking**: Multiple CI runs modifying state simultaneously
3. **No Manual Approval**: Production changes applied without review
4. **Insufficient Logging**: Unable to debug failed deployments
5. **State Not Encrypted**: Sensitive data exposed in S3 state files
6. **Wrong Branch Protection**: Allowing direct main branch commits

## Troubleshooting

| Issue | Solution |
|-------|----------|
| AWS credentials error | Verify secrets in GitHub Settings, check IAM permissions |
| Plan fails in CI but works locally | Check Terraform version, backend configuration, AWS region |
| Apply doesn't trigger | Verify `if` condition in workflow, check branch protection |
| State lock timeout | Check DynamoDB table, remove stuck lock records |
| Permission denied errors | Verify IAM role has required S3, DynamoDB, and EC2 permissions |

## Next Steps
- Proceed to Module 11 for testing and validation strategies
- Implement cost estimation with Infracost
- Set up policy as code with Sentinel or OPA
- Configure notifications for failed deployments

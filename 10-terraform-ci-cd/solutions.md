# Module 10: Terraform CI/CD - Solutions

## Exercise 1: Set Up GitHub Actions Workflow File

**Solution**:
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
```

**Explanation**: This creates the workflow file that GitHub Actions monitors. The `on` section defines triggers, and `env` sets global variables for all jobs.

---

## Exercise 2: Create Terraform Backend Configuration

**Solution**:
```bash
# Create S3 bucket
aws s3api create-bucket \
  --bucket terraform-state-bucket-$(date +%s) \
  --region us-east-1

# Enable versioning
aws s3api put-bucket-versioning \
  --bucket terraform-state-bucket \
  --versioning-configuration Status=Enabled

# Enable encryption
aws s3api put-bucket-encryption \
  --bucket terraform-state-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'

# Create DynamoDB table
aws dynamodb create-table \
  --table-name terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1
```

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

**Explanation**: S3 stores state files with versioning and encryption. DynamoDB prevents concurrent modifications through state locking.

---

## Exercise 3: Add Validate Job to Workflow

**Solution**:
```yaml
# .github/workflows/terraform.yml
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
```

**Commands to verify**:
```bash
# Run locally to test
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

**Explanation**: The validate job checks formatting, syntax, and structure without connecting to AWS or requiring credentials.

---

## Exercise 4: Add Plan Job to Workflow

**Solution**:
```yaml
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
```

**Explanation**: `needs: validate` ensures plan runs only after validate succeeds. Plan output saved as artifact for apply job to use.

---

## Exercise 5: Add GitHub Secrets

**Solution**:
```bash
# Via GitHub CLI
gh secret set AWS_ACCESS_KEY_ID --body "AKIAIOSFODNN7EXAMPLE"
gh secret set AWS_SECRET_ACCESS_KEY --body "wJalrXUtnFEMI/K7MDENG+bPxRfiCYEXAMPLEKEY"

# Verify secrets are set
gh secret list
```

**Explanation**: Secrets are encrypted and masked in logs. Only readable by workflow runs in the repository.

---

## Exercise 6: Add Apply Job with Approval

**Solution**:
```yaml
apply:
  runs-on: ubuntu-latest
  needs: plan
  if: github.ref == 'refs/heads/main' && github.event_name == 'push'
  environment:
    name: production
    approval_comment: "Deploying to production"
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

    - name: Notify Deployment
      if: success()
      uses: 8398a7/action-slack@v3
      with:
        status: ${{ job.status }}
        text: "Terraform apply completed successfully"
```

**Explanation**: Environment protection rules require manual approval. `if` condition ensures apply only runs on main branch.

---

## Exercise 7: Implement Cost Estimation

**Solution**:
```yaml
plan:
  steps:
    # ... existing steps ...

    - name: Install Infracost
      run: |
        curl -fsSL https://raw.githubusercontent.com/infracost/infracost/master/scripts/install.sh | sh

    - name: Generate Cost Estimate
      run: |
        infracost breakdown --path tfplan \
          --format json > infracost.json

    - name: Comment Cost to PR
      if: github.event_name == 'pull_request'
      uses: infracost/actions@v2
      with:
        path: tfplan
        format: sarif

    - name: Upload Cost Report
      uses: actions/upload-artifact@v3
      with:
        name: infracost-report
        path: infracost.json
```

**Commands to verify**:
```bash
# Install Infracost
curl -fsSL https://raw.githubusercontent.com/infracost/infracost/master/scripts/install.sh | sh

# Run cost estimation
infracost breakdown --path .
```

**Explanation**: Infracost estimates monthly costs before deployment. Costs appear in PR comments for review before approval.

---

## Exercise 8: Add Environment-Specific Workflows

**Solution**:
```yaml
# .github/workflows/terraform-dev.yml
name: Terraform Dev

on:
  push:
    branches:
      - develop

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: development
    env:
      TF_VAR_environment: dev
    steps:
      - uses: actions/checkout@v3
      - uses: hashicorp/setup-terraform@v2
      - run: terraform init -chdir=environments/dev
      - run: terraform apply -auto-approve -chdir=environments/dev
```

```hcl
# environments/dev/terraform.tfvars
environment = "dev"
instance_type = "t3.micro"
replica_count = 1

# environments/prod/terraform.tfvars
environment = "prod"
instance_type = "t3.large"
replica_count = 3
```

**Explanation**: Separate workflows per branch with environment-specific variables and approvers.

---

## Exercise 9: Implement State Locking & Disaster Recovery

**Solution**:
```yaml
# .github/workflows/backup-state.yml
name: Backup Terraform State

on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM daily

jobs:
  backup:
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Backup State File
        run: |
          TIMESTAMP=$(date +%Y-%m-%d_%H-%M-%S)
          aws s3 cp s3://terraform-state-bucket/prod/terraform.tfstate \
            s3://terraform-state-bucket/backups/terraform-$TIMESTAMP.tfstate

      - name: Clean Old Backups
        run: |
          aws s3 rm s3://terraform-state-bucket/backups/ \
            --recursive \
            --exclude "*" \
            --include "terraform-*" \
            --older-than 30
```

```bash
# Remove stuck state lock
aws dynamodb delete-item \
  --table-name terraform-locks \
  --key '{"LockID": {"S": "prod/terraform.tfstate"}}'
```

**Explanation**: Scheduled daily backups preserve state history. Lock removal command handles stuck locks from failed runs.

---

## Exercise 10: Create Complete Multi-Stage Pipeline

**Solution**:
```yaml
# .github/workflows/terraform-full.yml
name: Terraform Full Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  TF_VERSION: "1.5.0"

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: ${{ env.TF_VERSION }}
      - run: terraform fmt -check -recursive
      - run: terraform init -backend=false
      - run: terraform validate

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: bridgecrewio/checkov-action@master
        with:
          directory: .
          framework: terraform

  plan:
    runs-on: ubuntu-latest
    needs: [validate, security]
    steps:
      - uses: actions/checkout@v3
      - uses: hashicorp/setup-terraform@v2
      - uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      - run: terraform init
      - run: terraform plan -out=tfplan
      - uses: actions/upload-artifact@v3
        with:
          name: tfplan
          path: tfplan

  cost:
    runs-on: ubuntu-latest
    needs: plan
    steps:
      - uses: actions/checkout@v3
      - uses: actions/download-artifact@v3
        with:
          name: tfplan
      - uses: infracost/actions@v2
        with:
          path: tfplan

  apply:
    runs-on: ubuntu-latest
    needs: [plan, cost]
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    environment: production
    steps:
      - uses: actions/checkout@v3
      - uses: hashicorp/setup-terraform@v2
      - uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      - uses: actions/download-artifact@v3
        with:
          name: tfplan
      - run: terraform init
      - run: terraform apply -auto-approve tfplan
```

**Explanation**: Complete pipeline: validate → security → plan → cost → apply. Each stage depends on previous success.

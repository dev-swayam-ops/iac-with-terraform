# Module 10: Terraform CI/CD - Exercises

## Easy Exercises

### Exercise 1: Set Up GitHub Actions Workflow File
**Objective**: Create initial workflow structure for Terraform CI/CD

**Instructions**:
1. Create `.github/workflows/terraform.yml`
2. Add trigger on push to main branch
3. Add trigger on pull requests to main
4. Define basic environment variables (TF_VERSION: "1.5.0")
5. Create empty jobs section

**Success Criteria**:
- Workflow file exists in correct directory
- Workflow appears in GitHub Actions tab
- YAML syntax is valid (no parsing errors)

---

### Exercise 2: Create Terraform Backend Configuration
**Objective**: Set up S3 and DynamoDB for state management in CI/CD

**Instructions**:
1. Create S3 bucket for state files (enable versioning, encryption)
2. Create DynamoDB table with name "terraform-locks"
3. Add hash key "LockID" (string type)
4. Create backend.tf with S3 backend configuration
5. Document backend values in file

**Success Criteria**:
- S3 bucket created and accessible
- DynamoDB table created with correct schema
- `terraform init` succeeds with backend
- State file appears in S3

---

### Exercise 3: Add Validate Job to Workflow
**Objective**: Create a job that validates Terraform syntax

**Instructions**:
1. Create "validate" job in workflow
2. Use ubuntu-latest runner
3. Checkout code with actions/checkout
4. Set up Terraform with hashicorp/setup-terraform
5. Run `terraform validate` command
6. Make job fail if validation fails

**Success Criteria**:
- Workflow shows validate job
- Job runs on PR creation
- Invalid Terraform code causes job failure
- Valid code passes validation

---

### Exercise 4: Add Plan Job to Workflow
**Objective**: Create a job that generates Terraform plan

**Instructions**:
1. Create "plan" job (depends on validate job)
2. Configure AWS credentials from GitHub secrets
3. Run `terraform init` and `terraform plan`
4. Save plan output to file (tfplan)
5. Upload plan as artifact

**Success Criteria**:
- Plan job runs after validate succeeds
- Plan output generated without errors
- Artifact available for download
- Plan shows expected infrastructure changes

---

### Exercise 5: Add GitHub Secrets
**Objective**: Store AWS credentials securely for CI/CD

**Instructions**:
1. Navigate to repo Settings → Secrets and variables → Actions
2. Create AWS_ACCESS_KEY_ID secret
3. Create AWS_SECRET_ACCESS_KEY secret
4. Use secrets in workflow with `${{ secrets.SECRET_NAME }}`
5. Verify secrets are masked in logs

**Success Criteria**:
- Secrets created in GitHub UI
- CI/CD jobs can access secrets
- Credentials NOT visible in logs
- AWS API calls succeed with credentials

---

## Medium Exercises

### Exercise 6: Add Apply Job with Approval
**Objective**: Implement manual approval before production deployment

**Instructions**:
1. Create "apply" job (depends on plan job)
2. Set condition: only run on main branch push
3. Add environment protection rules requiring approval
4. Download and apply saved plan
5. Add notification on success/failure

**Success Criteria**:
- Apply job requires manual approval
- Approval can be granted/denied in GitHub
- Plan automatically applied after approval
- Deployment status visible in PR

---

### Exercise 7: Implement Cost Estimation
**Objective**: Add Infracost to estimate infrastructure costs

**Instructions**:
1. Create Infracost API key
2. Add cost estimation step to plan job
3. Show cost changes in PR comments
4. Add cost threshold (fail if over budget)
5. Generate cost report in JSON

**Success Criteria**:
- Infracost installed in workflow
- Cost estimates appear in PR
- Pipeline fails if cost exceeds threshold
- Historical cost tracking available

---

### Exercise 8: Add Environment-Specific Workflows
**Objective**: Create separate workflows for dev and prod environments

**Instructions**:
1. Create separate branch protection rules (dev, staging, prod)
2. Create environment-specific backend configs
3. Use matrix strategy to test multiple configurations
4. Set environment-specific variables
5. Require different approval levels

**Success Criteria**:
- Separate workflows for each environment
- Dev deploys automatically on merge
- Prod requires multiple approvals
- Different resource configurations per environment

---

### Exercise 9: Implement State Locking & Disaster Recovery
**Objective**: Configure state locking and backup strategy

**Instructions**:
1. Enable state versioning in S3
2. Create backup job that copies state daily
3. Implement state lock timeout handling
4. Add state file recovery procedure
5. Document rollback procedures

**Success Criteria**:
- Multiple state file versions in S3
- Daily backups created automatically
- State lock issues handled gracefully
- Rollback procedure documented and tested

---

### Exercise 10: Create Complete Multi-Stage Pipeline
**Objective**: Build production-ready CI/CD pipeline with all components

**Instructions**:
1. Combine all previous exercises
2. Create validate → plan → cost → apply workflow
3. Add security scanning (Checkov integration)
4. Implement approval gates at each stage
5. Add comprehensive logging and notifications

**Success Criteria**:
- Full pipeline execution on PR/merge
- All validation stages pass
- Cost estimates shown
- Security issues reported
- Manual approvals required for prod
- Complete audit trail available
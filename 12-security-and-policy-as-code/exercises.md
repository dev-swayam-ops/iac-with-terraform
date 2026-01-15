# Module 12: Security and Policy as Code - Exercises

## Easy Exercises

### Exercise 1: Identify Hardcoded Credentials
**Objective**: Find and remediate hardcoded secrets in Terraform code

**Instructions**:
1. Review existing Terraform files for hardcoded credentials
2. Look for password, token, api_key patterns
3. List all found secrets
4. Document where they appear
5. Mark them for remediation

**Success Criteria**:
- Identified all hardcoded secrets in code
- Created list of secrets to migrate
- No secrets visible in `terraform plan` output

---

### Exercise 2: Create AWS Secrets Manager Secret
**Objective**: Store a database password securely

**Instructions**:
1. Create a secret in AWS Secrets Manager
2. Name it `prod/database/password`
3. Set value to a complex password
4. Enable automatic rotation (30 days)
5. Tag it with Environment=production

**Success Criteria**:
- Secret created successfully
- Retrievable via AWS CLI
- Rotation configured
- Tags applied correctly

---

### Exercise 3: Create IAM Policy for Terraform User
**Objective**: Implement least-privilege access for Terraform

**Instructions**:
1. Create IAM user "terraform-ci-user"
2. Create policy allowing only required permissions
3. Limit to specific resources/actions
4. Deny dangerous actions (delete, destroy)
5. Document all allowed permissions

**Success Criteria**:
- IAM user created with no console access
- Policy attached with minimal permissions
- Can run terraform plan/apply
- Cannot delete resources directly

---

### Exercise 4: Enable CloudTrail Audit Logging
**Objective**: Track all Terraform-related API calls

**Instructions**:
1. Enable CloudTrail in AWS account
2. Create S3 bucket for logs
3. Configure logging for all regions
4. Set log retention to 90 days
5. Verify logging is active

**Success Criteria**:
- CloudTrail enabled and logging
- Log files appearing in S3
- All regions covered
- Retention policy set

---

### Exercise 5: Implement Sensitive Variable Marking
**Objective**: Prevent sensitive values from appearing in logs

**Instructions**:
1. Create variables for secrets (password, api_key)
2. Mark them with `sensitive = true`
3. Create outputs that reference them
4. Run plan and verify secrets are hidden
5. Test with different scenarios

**Success Criteria**:
- Sensitive values marked in variable definitions
- Plan output shows `<sensitive>` instead of values
- Logs don't contain actual secret values
- Apply succeeds without exposing secrets

---

## Medium Exercises

### Exercise 6: Create Sentinel Policy for Encryption
**Objective**: Enforce encryption on all data storage resources

**Instructions**:
1. Write Sentinel policy requiring encryption
2. Target: RDS, S3, EBS, Elasticache
3. Policy should deny non-encrypted resources
4. Create exemption mechanism for testing
5. Test against both compliant and non-compliant configs

**Success Criteria**:
- Policy blocks unencrypted resources
- Allows compliant resources
- Exemptions work correctly
- Can be integrated into CI/CD

---

### Exercise 7: Implement OPA/Rego Policy
**Objective**: Create policy for required resource tags

**Instructions**:
1. Write OPA/Rego policy checking resource tags
2. Require: Environment, CostCenter, Owner tags
3. Apply to all AWS resources
4. Create test cases with valid/invalid configs
5. Integrate into plan validation

**Success Criteria**:
- Policy written in Rego language
- Validates all required tags present
- Provides clear error messages
- Can run standalone on plan output

---

### Exercise 8: Set Up Vault for Secret Rotation
**Objective**: Implement automated secret rotation with HashiCorp Vault

**Instructions**:
1. Deploy Vault server (or use Vault Cloud)
2. Create secret engine for database credentials
3. Configure automatic rotation policy
4. Create Terraform auth method
5. Reference secrets in Terraform configuration

**Success Criteria**:
- Vault instance operational
- Secrets stored and retrievable
- Rotation running on schedule
- Terraform can authenticate to Vault

---

### Exercise 9: Configure Encrypted Remote State
**Objective**: Ensure state file is encrypted at rest

**Instructions**:
1. Create S3 bucket with encryption enabled
2. Block public access completely
3. Enable versioning for state backups
4. Configure KMS encryption with custom key
5. Verify encryption on state file

**Success Criteria**:
- State file encrypted with KMS
- Server-side encryption configured
- No public access possible
- Versioning enabled for recovery

---

### Exercise 10: Create Compliance Audit Report
**Objective**: Generate comprehensive security audit of infrastructure

**Instructions**:
1. Scan Terraform code with Checkov
2. Run Sentinel policies
3. Validate against CIS benchmark
4. Check for compliance violations
5. Generate report with remediation steps

**Success Criteria**:
- Audit report generated
- All violations documented
- Remediation steps provided
- Report includes compliance score

# Module 11: Testing and Validation - Exercises

## Easy Exercises

### Exercise 1: Run Terraform Format Check
**Objective**: Ensure consistent code formatting

**Instructions**:
1. Run `terraform fmt -check -recursive` on project
2. Identify any formatting issues
3. Fix issues with `terraform fmt -recursive`
4. Verify all files reformatted correctly
5. Commit formatted code

**Success Criteria**:
- No formatting issues reported
- All HCL files follow standard format
- Code changes only formatting (no logic)

---

### Exercise 2: Validate Terraform Configuration
**Objective**: Check syntax and structure of Terraform files

**Instructions**:
1. Run `terraform init -backend=false` (offline mode)
2. Run `terraform validate`
3. Fix any validation errors found
4. Verify validation passes on clean code
5. Test with intentionally broken code

**Success Criteria**:
- Validation passes on valid code
- Validation fails on broken code
- Error messages clearly identify issues
- No external AWS calls made

---

### Exercise 3: Install and Configure TFLint
**Objective**: Set up code linting for Terraform

**Instructions**:
1. Install TFLint
2. Create `.tflint.hcl` configuration file
3. Enable AWS plugin in config
4. Run `tflint --init` to download plugins
5. Run `tflint` and review findings

**Success Criteria**:
- TFLint installed and executable
- Configuration file created and valid
- Plugins downloaded successfully
- Lint report generated

---

### Exercise 4: Create TFLint Rules Configuration
**Objective**: Customize linting rules for project standards

**Instructions**:
1. Define rules for deprecated syntax
2. Enable unused variable detection
3. Enable AWS-specific rules (instance types, regions)
4. Disable rules that don't apply to project
5. Document rule decisions in comments

**Success Criteria**:
- Configuration file contains custom rules
- Rules aligned with team standards
- Comments explain disabled rules
- All rules validated in config syntax

---

### Exercise 5: Install and Run Checkov
**Objective**: Scan for security vulnerabilities

**Instructions**:
1. Install Checkov: `pip install checkov`
2. Run scan: `checkov -d . --framework terraform`
3. Review findings (high severity first)
4. Fix critical security issues
5. Rerun scan to verify fixes

**Success Criteria**:
- Checkov installed and runs successfully
- Scan completes without errors
- Security issues identified and logged
- Critical issues fixed

---

## Medium Exercises

### Exercise 6: Create Custom Security Policy
**Objective**: Enforce organization-specific security rules

**Instructions**:
1. Create `.checkov.yaml` suppression file
2. Document why specific checks are suppressed
3. Identify custom checks needed
4. Create custom check for project-specific rule
5. Integrate custom check into scan

**Success Criteria**:
- Suppression file created and documented
- Custom check implemented
- Scan uses custom check
- False positives suppressed appropriately

---

### Exercise 7: Set Up Terratest Framework
**Objective**: Create infrastructure unit tests

**Instructions**:
1. Create test directory structure
2. Set up Go test environment
3. Create basic Terratest test file
4. Test module with `terraform init` and `apply`
5. Verify test output parsing

**Success Criteria**:
- Test directory created
- Go.mod file configured
- Test compiles without errors
- Test runs and completes

---

### Exercise 8: Write Module Tests
**Objective**: Test Terraform module functionality

**Instructions**:
1. Create test for VPC module
2. Verify outputs are generated correctly
3. Test with different variable inputs
4. Verify AWS resources created
5. Add assertions for resource properties

**Success Criteria**:
- Module test file created
- Test applies module successfully
- Outputs validated
- Test cleanup succeeds
- Test duration reasonable (< 10 min)

---

### Exercise 9: Implement Test Coverage Reporting
**Objective**: Measure which resources are tested

**Instructions**:
1. Create test matrix for multiple scenarios
2. Run tests with coverage tracking
3. Generate coverage report
4. Identify untested resources
5. Document coverage goals

**Success Criteria**:
- Coverage report generated
- Test matrix covers scenarios
- Coverage metrics documented
- Coverage trending tracked

---

### Exercise 10: Create Comprehensive Validation Pipeline
**Objective**: Combine all validation tools into workflow

**Instructions**:
1. Create script that runs all validators
2. Execute in order: fmt → validate → tflint → checkov → tests
3. Exit with error if any step fails
4. Generate consolidated report
5. Document validation process

**Success Criteria**:
- Script runs all validations
- Single command triggers full suite
- Report generated in readable format
- Can integrate into CI/CD
- Documentation complete
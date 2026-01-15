# Module 14: Exercises - Troubleshooting and Debugging

## Exercise 1: Enable Debug Logging (Easy)
**Objective**: Learn to enable and interpret debug logs

Enable TF_LOG and run terraform plan on a simple configuration. Capture and analyze the output.

**Steps**:
1. Create a simple main.tf with one AWS resource
2. Set TF_LOG environment variable to DEBUG
3. Set TF_LOG_PATH to save logs to file
4. Run `terraform init` and `terraform plan`
5. Examine the debug log file for API calls and resource states

**Expected Output**:
- Debug logs showing Terraform initialization
- AWS API calls being logged
- Resource evaluation details
- No plan changes (since creating new resources)

**Validation**:
```bash
# Check logs exist
ls -la terraform-debug.log

# Search for API calls
grep "aws\|API" terraform-debug.log

# Verify plan output
terraform plan 2>&1 | tail -20
```

---

## Exercise 2: Diagnose State File Issues (Easy)
**Objective**: Identify when state file is out of sync with actual infrastructure

Create a scenario where Terraform state differs from AWS resources.

**Steps**:
1. Create a Terraform configuration with an S3 bucket
2. Apply it to create the resource
3. Manually delete the S3 bucket in AWS console
4. Run `terraform plan` and observe the error
5. Use `terraform state list` and `terraform state show` to diagnose

**Expected Output**:
- Plan shows error about missing S3 bucket
- State list shows the bucket resource
- State show displays outdated bucket information

**Validation**:
```bash
# List state resources
terraform state list

# Show specific resource
terraform state show aws_s3_bucket.example

# Plan detects the issue
terraform plan 2>&1 | grep -i "error\|missing"
```

---

## Exercise 3: Analyze Provider Errors (Easy)
**Objective**: Interpret common provider error messages

Trigger common AWS provider errors and understand their causes.

**Steps**:
1. Try to create resource in non-existent region (provider error)
2. Try to reference non-existent AWS resource type (provider error)
3. Try to use invalid IAM role in resource (authentication error)
4. Observe and document each error message
5. Map error to cause to solution

**Expected Output**:
- Region error: "InvalidRegionError"
- Invalid type error: "resource type not found"
- Auth error: "not authorized"

**Validation**:
```bash
# Each error should be documented
# Examples:
# - Invalid region → Error message → Solution (use valid region)
# - Invalid type → Error message → Solution (check provider docs)
# - Invalid IAM → Error message → Solution (verify IAM permissions)
```

---

## Exercise 4: Troubleshoot Variable Interpolation (Medium)
**Objective**: Debug variable reference errors in Terraform code

Create configuration with intentional variable errors.

**Steps**:
1. Create variables.tf with typed variables
2. Reference variables incorrectly in main.tf (wrong type, missing, typo)
3. Run `terraform plan` and see validation errors
4. Use error messages to identify each issue
5. Fix each variable reference

**Expected Output**:
- Type mismatch errors
- Missing variable reference errors
- Invalid interpolation syntax errors

**Example Errors**:
```
Error: Invalid resource argument
Unexpected "0" in: resource.aws_instance.example[0]

Error: Invalid expression
Variable must be of type string, got: number
```

**Validation**:
```bash
# Plan should succeed after fixes
terraform plan
# Output: No changes, infrastructure up-to-date
```

---

## Exercise 5: Fix State Lock Issues (Medium)
**Objective**: Handle state locking problems in concurrent operations

Simulate and resolve state lock timeouts.

**Steps**:
1. Enable remote state with DynamoDB locking
2. Start one Terraform operation (long-running)
3. Attempt another Terraform operation from different terminal
4. Observe lock timeout error
5. Force-unlock if necessary
6. Understand when locking fails

**Expected Output**:
- First operation: Acquires lock successfully
- Second operation: "Error acquiring the state lock"
- Lock timeout after specified duration
- Force unlock resolves the issue

**Commands**:
```bash
# View lock
terraform force-unlock <LOCK_ID>

# Check DynamoDB locks
aws dynamodb scan --table-name terraform-locks
```

**Validation**:
```bash
# All locks released after operations
aws dynamodb scan --table-name terraform-locks \
  | grep -i "Item"
# Should be empty
```

---

## Exercise 6: Analyze Error Log Patterns (Medium)
**Objective**: Parse complex error scenarios from logs

Create and debug a complex error situation using logs.

**Steps**:
1. Create multiple resources with interdependencies
2. Introduce an error (invalid security group rule, etc.)
3. Enable debug logging at TRACE level
4. Run `terraform apply` and collect logs
5. Analyze logs to find root cause
6. Track error propagation through log

**Expected Output**:
- TRACE logs showing every function call
- Error origin identification
- Error message propagation
- Resource dependency chain visible in logs

**Log Analysis**:
```bash
# Find error origin
grep -n "error\|failed" terraform-debug.log | head

# Trace back to configuration
grep -B 20 "error" terraform-debug.log | tail -30

# Follow resource dependencies
grep "depends_on\|depends" terraform-debug.log
```

**Validation**:
```bash
# Should identify:
# 1. Initial error location
# 2. Error cause
# 3. Resource affected
# 4. Dependency chain
```

---

## Exercise 7: Debug Dynamic Blocks (Medium)
**Objective**: Troubleshoot complex dynamic block behavior

Create configuration using dynamic blocks and debug rendering issues.

**Steps**:
1. Create configuration with dynamic security group rules
2. Introduce error in dynamic block iteration (invalid reference)
3. Use terraform console to debug dynamic expressions
4. Identify why iteration fails
5. Use -json output to see evaluated values
6. Fix the dynamic block

**Expected Output**:
- Error: Invalid value for for_each
- Terraform console showing evaluated variables
- Fixed dynamic block rendering correctly

**Commands**:
```bash
# Use terraform console for debugging
terraform console
> module.vpc.var.security_rules
> [for rule in var.security_rules : rule.from_port]

# Show JSON plan to see dynamic evaluation
terraform plan -json | jq '.resource_changes'
```

**Validation**:
```bash
# Plan succeeds without dynamic errors
terraform plan 2>&1 | grep -i "for_each\|dynamic"
# Should show no errors about iteration
```

---

## Exercise 8: Handle Provider Versioning Issues (Medium)
**Objective**: Diagnose and fix provider version mismatches

Create scenarios with version constraint problems.

**Steps**:
1. Specify very restrictive provider version constraint
2. Attempt `terraform init` with incompatible provider
3. Observe version mismatch error
4. Check installed vs. required versions
5. Update version constraints appropriately
6. Verify compatibility

**Expected Output**:
- Init fails with version constraint error
- `.terraform.lock.hcl` shows installed version
- Error message: "version constraint: ... not compatible"

**Commands**:
```bash
# View version constraints
cat terraform.tf | grep -A 5 "terraform {"

# Check installed provider version
cat .terraform/providers/*/*/CHANGELOG* | head

# View lock file
cat .terraform.lock.hcl
```

**Validation**:
```bash
# Init succeeds after fixing version
terraform init

# Verify provider version
terraform providers
# Shows compatible version installed
```

---

## Exercise 9: Troubleshoot Resource Attribute Errors (Medium)
**Objective**: Debug missing or invalid resource attributes

Create resources with attribute errors.

**Steps**:
1. Reference non-existent resource attribute in outputs
2. Use wrong attribute type (string vs. list)
3. Access attribute on wrong resource type
4. Run `terraform plan` and see attribute errors
5. Use AWS documentation to find correct attributes
6. Fix all attribute references

**Expected Output**:
- Error: Invalid reference to resource attribute
- Error: Cannot index unsupported type
- Messages point to exact invalid references

**Example**:
```hcl
# Invalid: aws_s3_bucket has no 'subnet_ids'
output "subnets" {
  value = aws_s3_bucket.example.subnet_ids
}
# Error: The bucket resource has no subnet_ids attribute
```

**Validation**:
```bash
# Plan succeeds with correct attributes
terraform plan
terraform output
# All outputs display correctly
```

---

## Exercise 10: Complete Debugging Scenario (Medium)
**Objective**: Combine all debugging skills to resolve complex issue

Solve a complex scenario with multiple interrelated issues.

**Scenario**:
- Multi-resource configuration with dependencies
- Contains: VPC, security group, instance, EBS volume
- Issues: state corruption, version mismatch, attribute error, configuration typo
- Must identify and fix all issues

**Steps**:
1. Review configuration and error message
2. Enable debug logging to TRACE level
3. Run terraform validate and capture errors
4. Use state commands to diagnose state issues
5. Check provider versions and compatibility
6. Review all resource attributes against docs
7. Fix each issue systematically
8. Verify resolution with clean plan

**Expected Fixes**:
- State: Remove corrupted resource with `terraform state rm`
- Version: Update provider constraint in terraform.tf
- Attributes: Fix resource attribute references
- Configuration: Correct HCL syntax errors
- Dependencies: Add explicit `depends_on` if needed

**Validation**:
```bash
# Final state should be clean
terraform plan
# Output: No changes, infrastructure up-to-date

# All resources accounted for
terraform state list
# Shows all expected resources

# Debug logs show clean execution
grep -i "error" terraform-debug.log
# Should be minimal or none
```

---

## Summary

These exercises progress from basic log interpretation to complex multi-issue debugging scenarios. Complete them in order to build confidence with Terraform troubleshooting:

1. **Exercises 1-3**: Fundamental debugging skills (logging, state, errors)
2. **Exercises 4-6**: Intermediate debugging (variables, locks, log analysis)
3. **Exercises 7-9**: Advanced topics (dynamic blocks, versioning, attributes)
4. **Exercise 10**: Integration of all skills

Practice running each exercise multiple times with different configurations to build expertise.

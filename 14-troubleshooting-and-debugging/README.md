# Module 14: Troubleshooting and Debugging

## What You'll Learn
- **Debug Logging**: Using TF_LOG to capture detailed execution information
- **Error Messages**: Understanding and interpreting Terraform error messages
- **State Issues**: Diagnosing and fixing state file problems
- **Provider Issues**: Troubleshooting provider-specific errors
- **Network Problems**: Debugging connectivity and API issues
- **Resource Conflicts**: Identifying and resolving resource conflicts
- **Log Analysis**: Parsing logs to find root causes
- **Performance Debugging**: Finding bottlenecks in Terraform operations

## Prerequisites
- Completed modules 00-13 (full Terraform experience)
- Ability to read error messages and logs
- Understanding of Terraform lifecycle
- Basic knowledge of AWS APIs
- Terraform v1.5.0+

## Key Concepts

### Debug Logging
- TF_LOG environment variable enables detailed logging
- Levels: TRACE, DEBUG, INFO, WARN, ERROR
- TRACE captures most detailed information
- Logs show API calls, resource state changes, variable evaluations

### Error Messages
- Error format: `Error: description at location`
- Warning format: `Warning: description at location`
- Location helps identify exact line causing issue
- Look at context lines for understanding

### State Issues
- State corruption causes resource conflicts
- Lock timeouts indicate concurrent operations
- Missing resources indicate manual deletions
- Version mismatches cause state errors

### Provider Issues
- Authentication failures indicate credential problems
- Rate limiting requires retry logic
- API incompatibility suggests version mismatch
- Region issues indicate configuration errors

## Hands-on Lab: Debug State Corruption

### Step 1: Enable Debug Logging
```bash
# Set debug level
export TF_LOG=DEBUG
export TF_LOG_PATH=terraform-debug.log

# Run problematic command
terraform plan

# View logs
cat terraform-debug.log | grep -i error
```

### Step 2: Inspect State File
```bash
# View raw state
terraform state list
terraform state show resource.name

# Check for orphaned resources
terraform state list | while read resource; do
  terraform state show "$resource" | grep -i "id\|arn"
done
```

### Step 3: Identify the Issue
```bash
# Look for common issues in debug log
grep -E "error|Error|failed|Failed" terraform-debug.log

# Check specific resource state
terraform state show aws_instance.example

# Compare with AWS
aws ec2 describe-instances --instance-ids i-1234567890abcdef0
```

### Step 4: Fix the Issue
```bash
# Option 1: Force refresh
terraform refresh

# Option 2: Import resource if missing
terraform import aws_instance.example i-1234567890abcdef0

# Option 3: Remove and re-create
terraform state rm aws_instance.example
terraform plan  # will show create action
terraform apply
```

### Step 5: Verify Resolution
```bash
# Check state is consistent
terraform plan
# Expected: No changes, infrastructure up-to-date

# Verify resource exists
terraform state show aws_instance.example
aws ec2 describe-instances --instance-ids i-xxx
```

## Validation
```bash
# Plan shows no changes
terraform plan
# Output: No changes. Infrastructure is up-to-date.

# State file is valid
terraform state list
# Shows all expected resources

# No error messages
terraform validate
# Output: Success! The configuration is valid.
```

## Cleanup
```bash
# Disable debug logging
unset TF_LOG
unset TF_LOG_PATH

# Clean up debug logs
rm -f terraform-debug.log

# Reset state if needed
terraform destroy
```

## Common Mistakes
1. **Not Checking Logs**: Ignoring TF_LOG output when errors occur
2. **Manual Infrastructure Changes**: Editing AWS resources outside Terraform
3. **State File Tampering**: Editing state.json directly
4. **Ignoring Warnings**: Warnings often indicate future problems
5. **Not Using Debug Mode**: Struggling without TF_LOG=DEBUG output

## Troubleshooting

| Error | Cause | Solution |
|-------|-------|----------|
| "resource still exists" | Manual deletion outside Terraform | Use `terraform import` or `terraform state rm` |
| "invalid resource address" | Typo in resource name | Check resource names in state list |
| "state lock acquire failed" | Another operation in progress | Wait for lock release, remove if stuck |
| "timeout waiting for state lock" | Deadlock in state locking | Manually remove lock from DynamoDB |
| "inconsistent provider" | Provider version mismatch | Run `terraform init -upgrade` |

## Next Steps
- Practice debugging with intentional errors
- Build custom error detection scripts
- Set up automated state validation
- Create incident response runbooks

# Module 14: Cheatsheet - Troubleshooting and Debugging

## Quick Reference

### Debug Logging

| Objective | Command |
|-----------|---------|
| Enable debug logs | `export TF_LOG=DEBUG` |
| Enable trace (verbose) | `export TF_LOG=TRACE` |
| Save to file | `export TF_LOG_PATH=debug.log` |
| Log levels | TRACE > DEBUG > INFO > WARN > ERROR |
| Disable logs | `unset TF_LOG` |

### State Commands

| Command | Purpose |
|---------|---------|
| `terraform state list` | Show all resources in state |
| `terraform state show resource` | Show specific resource details |
| `terraform state rm resource` | Remove resource from state |
| `terraform state mv src dst` | Rename/move resource |
| `terraform state pull` | Download state file |
| `terraform state push file` | Upload state file |
| `terraform state replace-provider old new` | Change provider |
| `terraform state validate` | Check state validity |
| `terraform refresh` | Refresh state from AWS |

### Error Diagnosis

| Error Message | Likely Cause | Solution |
|---------------|-------------|----------|
| "resource still exists" | Manual deletion outside Terraform | Use `terraform state rm` |
| "invalid resource address" | Typo in resource name | Check state list for correct name |
| "not authorized to perform" | IAM permissions missing | Add required permissions to IAM role |
| "InvalidSignatureException" | Invalid AWS credentials | Check AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY |
| "timeout waiting for state lock" | Stuck lock in DynamoDB | Use `terraform force-unlock` |
| "Error reading...does not exist" | Resource manually deleted | Import with `terraform import` |
| "Inappropriate value for attribute" | Type mismatch | Check variable types |
| "Invalid reference" | Undefined variable/resource | Check for typos |
| "for_each value depends on resource" | Circular dependency | Restructure dependencies |

### Validation Commands

| Command | Purpose |
|---------|---------|
| `terraform validate` | Validate HCL syntax |
| `terraform format -recursive` | Format all Terraform files |
| `terraform fmt -check` | Check if formatting needed |
| `terraform init -upgrade` | Upgrade provider versions |
| `terraform providers` | Show installed providers |
| `terraform console` | Interactive evaluate expressions |
| `terraform plan -json` | JSON output for parsing |
| `terraform plan -out=file` | Save plan for review |

### Import Resources

| Task | Command |
|------|---------|
| Import existing resource | `terraform import aws_s3_bucket.example my-bucket` |
| Import with address mapping | `terraform import aws_instance.web i-1234567890abcdef0` |
| List importable resource types | Check provider documentation |
| Verify import successful | `terraform state show resource` |

### Lock Management

| Task | Command |
|------|---------|
| View all locks | `aws dynamodb scan --table-name terraform-locks` |
| View specific lock | `aws dynamodb get-item --table-name terraform-locks --key '{"LockID":{"S":"lock-id"}}'` |
| Force unlock | `terraform force-unlock LOCK_ID` |
| Delete all locks | `aws dynamodb delete-table --table-name terraform-locks` |
| Force kill operation | Cancel process and wait for lock timeout |

### Debug Flags

| Flag | Purpose | Example |
|------|---------|---------|
| `-input=false` | Disable interactive prompts | `terraform plan -input=false` |
| `-lock=false` | Skip state locking | `terraform plan -lock=false` |
| `-no-color` | Disable colored output | `terraform plan -no-color` |
| `-parallelism=n` | Limit parallel operations | `terraform apply -parallelism=2` |
| `-auto-approve` | Skip approval prompt | `terraform apply -auto-approve` |
| `-compact-warnings` | Summarize warnings | `terraform plan -compact-warnings` |
| `-json` | Output as JSON | `terraform plan -json > plan.json` |

### Variable Debugging

| Task | Command |
|------|---------|
| Show variable value | `terraform console` then `var.variable_name` |
| Show all variables | `terraform console` then `var.*` |
| Evaluate expression | `terraform console` then `expression` |
| Test conditional | `terraform console` then `condition ? true_val : false_val` |

### Log Analysis Commands

| Command | Purpose |
|---------|---------|
| `grep -i "error" debug.log` | Find all errors |
| `grep -i "warn" debug.log` | Find all warnings |
| `tail -f debug.log` | Follow log in real-time |
| `wc -l debug.log` | Count log lines |
| `grep "module\.\|resource\." debug.log` | Find resource references |
| `grep "timestamp\|duration" debug.log` | Find performance info |

### JSON Plan Analysis

| Task | Command |
|------|---------|
| Get plan as JSON | `terraform plan -json > plan.json` |
| Show resource changes | `jq '.resource_changes' plan.json` |
| Find additions | `jq '.resource_changes[] | select(.change.actions[]==\"create\")' plan.json` |
| Find deletions | `jq '.resource_changes[] | select(.change.actions[]==\"delete\")` |
| Count changes | `jq '.resource_changes | length' plan.json` |

### Performance Debugging

| Command | Purpose |
|---------|---------|
| `terraform plan -out=file` | Save plan for inspection |
| `time terraform apply` | Measure execution time |
| `TF_LOG=TRACE terraform plan` | Trace all operations |
| `terraform apply -parallelism=1` | Debug ordering issues |
| `terraform graph` | Show resource dependencies |

### Common Issues and Fixes

| Issue | Quick Fix |
|-------|-----------|
| Slow `terraform init` | Run `terraform init -upgrade` |
| Stuck operation | Cancel and wait 2-3 min for lock timeout |
| Plan shows unexpected changes | Run `terraform refresh` |
| Can't connect to provider | Check AWS credentials and region |
| Type errors in variables | Use `terraform console` to debug |
| Missing resource attributes | Consult AWS provider documentation |
| Syntax errors in HCL | Run `terraform fmt -recursive` |
| Version conflicts | Run `terraform init -upgrade` |

### Useful Environment Variables

| Variable | Purpose |
|----------|---------|
| `TF_LOG` | Set log level (TRACE, DEBUG, INFO, WARN, ERROR) |
| `TF_LOG_PATH` | Write logs to file |
| `TF_LOG_CORE` | Core Terraform logging |
| `TF_LOG_PROVIDER` | Provider logging |
| `TF_INPUT` | Set to false to skip prompts |
| `TF_VAR_name` | Set variable via environment |
| `AWS_PROFILE` | Use specific AWS profile |
| `AWS_REGION` | Override AWS region |

### Debugging Checklist

**Before reporting issue:**
- [ ] Run `terraform validate`
- [ ] Run `terraform fmt -recursive`
- [ ] Enable `TF_LOG=DEBUG`
- [ ] Check state consistency with `terraform refresh`
- [ ] Review error message carefully
- [ ] Search documentation for error message
- [ ] Try `terraform init -upgrade`
- [ ] Check AWS credentials are valid
- [ ] Verify IAM permissions

**Collecting information for support:**
- [ ] Terraform version: `terraform version`
- [ ] Provider version: `terraform providers`
- [ ] HCL files (sanitized)
- [ ] Plan output: `terraform plan -json`
- [ ] Debug logs: `TF_LOG=DEBUG terraform plan 2>&1 | tee debug.log`
- [ ] State file (if not sensitive): `terraform state pull`

### Quick Troubleshooting Steps

```bash
# 1. Validate configuration
terraform validate

# 2. Format code
terraform fmt -recursive

# 3. Enable debug logging
export TF_LOG=DEBUG
export TF_LOG_PATH=debug.log

# 4. Try plan again
terraform plan

# 5. Check state
terraform state list
terraform state show problematic_resource

# 6. Refresh state
terraform refresh

# 7. Try plan again
terraform plan

# 8. If manual changes detected
terraform state rm resource_name
terraform import resource_type.name resource_id

# 9. Final validation
terraform plan
# Should show expected changes
```

### Advanced Debugging

| Scenario | Solution |
|----------|----------|
| Dynamic block issues | Use `terraform console` to evaluate expressions |
| Complex conditionals | Test in console: `condition ? value1 : value2` |
| For-each iteration problems | Check variable in console: `var.map_variable` |
| Module variable passing | Use `terraform console` to inspect module outputs |
| Data source issues | Check data in console: `data.source.name` |
| Computed attributes | Use `terraform state show` to see actual values |
| Provider conflicts | Check `.terraform/providers` directory |
| Lock file issues | Delete `.terraform.lock.hcl` and re-run `terraform init` |

### Recovery Procedures

| Issue | Steps |
|-------|-------|
| **Corrupted State** | 1. Backup: `terraform state pull > backup.json` 2. Edit state 3. Push: `terraform state push edited.json` |
| **Stuck Lock** | 1. Identify lock: `aws dynamodb scan --table terraform-locks` 2. Force unlock: `terraform force-unlock LOCK_ID` |
| **Lost Resources** | 1. Find in AWS 2. Import: `terraform import resource.name aws_id` |
| **Wrong Region** | 1. Update provider region 2. Re-initialize: `terraform init` 3. Re-import resources |
| **Version Mismatch** | 1. Check constraint: grep terraform {} 2. Update: `terraform init -upgrade` 3. Re-initialize all modules |

---

**Pro Tips:**
- Always backup state before manual edits
- Use version control for all Terraform code
- Enable state locking in production
- Test in dev before prod changes
- Keep detailed logs for auditing
- Document custom troubleshooting procedures
- Automate validation checks in CI/CD

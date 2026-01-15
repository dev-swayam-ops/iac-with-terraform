# Module 13: Terraform Performance and Optimization - Exercises

## Easy Exercises

### Exercise 1: Enable Plugin Caching
**Objective**: Speed up terraform init by caching provider plugins

**Instructions**:
1. Create plugin cache directory
2. Configure `.terraformrc` to use cache
3. Run `terraform init` and time it
4. Run init again to verify caching
5. Check plugin cache directory contents

**Success Criteria**:
- Cache directory created at `~/.terraform.d/plugin-cache`
- Second init significantly faster (plugin reuse)
- Plugins stored in cache directory
- `.terraformrc` properly configured

---

### Exercise 2: Measure Terraform Init Performance
**Objective**: Establish baseline performance metrics

**Instructions**:
1. Run `time terraform init` and record duration
2. Vary plugin cache settings
3. Test with different provider versions
4. Document findings in performance log
5. Identify slowest components

**Success Criteria**:
- Baseline measurements recorded
- Different scenarios tested
- Performance variations documented
- Bottlenecks identified

---

### Exercise 3: Optimize Parallelism Settings
**Objective**: Find optimal parallelism level for your infrastructure

**Instructions**:
1. Run terraform apply with default parallelism (10)
2. Re-run with parallelism=5
3. Re-run with parallelism=20
4. Compare execution times
5. Note any API rate limit errors

**Success Criteria**:
- Applied at multiple parallelism levels
- Execution times recorded
- Optimal level identified
- No resource dependency conflicts

---

### Exercise 4: Disable Unnecessary Provider Validation
**Objective**: Speed up provider initialization

**Instructions**:
1. Create provider config with full validation
2. Time the operation
3. Add `skip_credentials_validation = true`
4. Time again and compare
5. Document performance improvement

**Success Criteria**:
- Validation disabled appropriately
- Init time reduced
- No impact on infrastructure creation
- Configuration documented

---

### Exercise 5: Analyze Terraform State File Size
**Objective**: Monitor state file growth and impact

**Instructions**:
1. Check current state file size
2. Run `terraform plan` and monitor refresh time
3. Identify largest resources in state
4. Analyze memory usage during operations
5. Document state management recommendations

**Success Criteria**:
- State file size documented
- Resource count identified
- Refresh performance measured
- Optimization opportunities noted

---

## Medium Exercises

### Exercise 6: Implement Terraform Cloud Caching
**Objective**: Use remote state caching for faster operations

**Instructions**:
1. Configure Terraform Cloud backend
2. Enable state caching in cloud config
3. Run plan operation and note duration
4. Run again (should use cache)
5. Compare performance improvement

**Success Criteria**:
- Terraform Cloud configured
- Caching enabled in workspace
- Subsequent plans use cache
- Performance metrics captured

---

### Exercise 7: Optimize Module Composition
**Objective**: Redesign modules for faster operations

**Instructions**:
1. Review existing module structure
2. Identify modules with many dependencies
3. Break into smaller, focused modules
4. Measure apply time improvements
5. Document optimization changes

**Success Criteria**:
- Modules refactored for efficiency
- Apply time reduced
- No functionality lost
- Changes documented

---

### Exercise 8: Configure Provider Connection Pooling
**Objective**: Improve AWS provider efficiency

**Instructions**:
1. Create provider configuration with connection settings
2. Set `http_retry_max_attempts = 5`
3. Set `http_retry_timeout = 5`
4. Configure multiple providers by region
5. Measure improvement in apply time

**Success Criteria**:
- Connection pooling configured
- Retry logic implemented
- Multi-region setup working
- Performance improvement documented

---

### Exercise 9: Use -refresh=false for Performance
**Objective**: Speed up apply when refresh not needed

**Instructions**:
1. Run `terraform apply` normally
2. Record execution time
3. Run with `-refresh=false`
4. Record execution time
5. Compare and document differences

**Success Criteria**:
- Timing measurements taken
- Refresh disabled appropriately
- Apply time reduced
- Use cases documented

---

### Exercise 10: Create Performance Optimization Checklist
**Objective**: Build comprehensive performance improvement plan

**Instructions**:
1. Audit current Terraform setup
2. Identify all optimization opportunities
3. Prioritize improvements by impact
4. Implement top 3 optimizations
5. Create baseline and post-optimization metrics

**Success Criteria**:
- Optimization checklist created
- Improvements prioritized
- Top 3 implemented
- Performance improvement measurable (10%+ target)
- Metrics before/after documented

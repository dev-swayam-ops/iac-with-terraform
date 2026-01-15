# Exercises: Terraform Language (HCL)

## Exercise 1: String Interpolation
**Difficulty:** Easy
**Task:** Create variables with string interpolation in tags.
**Steps:**
- Create 3 variables: environment, application, version
- Interpolate them into resource tag: "${var.application}-${var.environment}-v${var.version}"
- Output the interpolated value
- **Success Criteria:** Output shows correct interpolation like "web-prod-v2"

## Exercise 2: List and Map Variables
**Difficulty:** Easy
**Task:** Define and use complex variable types.
**Steps:**
- Create variable with type `list(string)` for availability zones
- Create variable with type `map(string)` for environment configs
- Use in resource definition
- Output a value from the map
- **Success Criteria:** Variables work and output shows correct map value

## Exercise 3: Variable Validation Rules
**Difficulty:** Easy
**Task:** Add validation to enforce constraints on variables.
**Steps:**
- Create string variable with validation (allowed values)
- Create number variable with validation (range check)
- Try valid and invalid values
- **Success Criteria:** Invalid values rejected with custom error message

## Exercise 4: Conditional Expressions
**Difficulty:** Easy
**Task:** Use ternary operator for conditional logic.
**Steps:**
- Create variable for instance_count
- Use conditional to set instance_type (t2.micro for < 5, t2.small for >= 5)
- Use conditional to set volume_size (10 for dev, 50 for prod)
- Apply and verify correct types are used
- **Success Criteria:** Conditional logic works correctly for both conditions

## Exercise 5: Local Values
**Difficulty:** Easy
**Task:** Define and use local values to simplify code.
**Steps:**
- Create locals.tf with 5 local values (common_tags, env_suffix, region_map, etc.)
- Reference locals in resources and outputs
- Verify locals reduce code repetition
- **Success Criteria:** Locals correctly referenced in multiple places

## Exercise 6: For Loop with Lists
**Difficulty:** Medium
**Task:** Create list of names using for loop in locals.
**Steps:**
- Create variable with environment name
- Use for loop to generate list of 10 instance names: "env-instance-1" to "env-instance-10"
- Reference in outputs
- Count should be 10 (can't hardcode)
- **Success Criteria:** Output shows correct list of computed names

## Exercise 7: Create Resources with count
**Difficulty:** Medium
**Task:** Use count meta-argument to create multiple resources.
**Steps:**
- Create variable: num_buckets (default 3)
- Create S3 buckets using count
- Name each bucket uniquely: "${environment}-bucket-${count.index}"
- Create outputs with all bucket names using splat syntax
- **Success Criteria:** Correct number of buckets created with unique names

## Exercise 8: For-Each with Map
**Difficulty:** Medium
**Task:** Use for_each to create resources from a map.
**Steps:**
- Create variable: environments as map (dev = "t2.micro", prod = "t2.small")
- Create EC2 instances using for_each over the map
- Each instance inherits instance_type from map value
- Output map of environment names to instance IDs
- **Success Criteria:** Each environment gets correct instance type

## Exercise 9: Conditional Resource Creation
**Difficulty:** Medium
**Task:** Create resource only under certain conditions.
**Steps:**
- Create variable: create_backup (boolean, default false)
- Conditionally create S3 bucket for backups: count = var.create_backup ? 1 : 0
- Create conditional output that shows bucket name only if created
- Test with both true and false values
- **Success Criteria:** Resource only appears in plan when condition is true

## Exercise 10: Complex Data Structure with Merge
**Difficulty:** Medium
**Task:** Combine maps and use merge function.
**Steps:**
- Create base_tags map in locals
- Create environment_tags map in variables
- Use merge() to combine them in local common_tags
- Apply to 3 different resources
- Verify all tags are applied to all resources
- **Success Criteria:** Resources have both base and environment tags

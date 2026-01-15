# Exercises: State and Backends

## Exercise 1: Understand State File Structure
**Difficulty:** Easy
**Task:** Create simple resource and examine state file structure.
**Steps:**
- Create main.tf with one S3 bucket resource
- Run `terraform init` and `terraform apply`
- Run `cat terraform.tfstate` and examine JSON structure
- Identify: resources, attributes, metadata sections
- **Success Criteria:** Can explain state file sections

## Exercise 2: Inspect State with Commands
**Difficulty:** Easy
**Task:** Use Terraform state commands to query state.
**Steps:**
- Create 3 resources (S3 bucket, VPC, subnet)
- Run `terraform state list`
- Run `terraform state show` for each resource
- Output specific attribute values
- **Success Criteria:** All 3 resources listed and attributes displayed

## Exercise 3: Sensitive Data in State
**Difficulty:** Easy
**Task:** Store sensitive value and verify it appears in state.
**Steps:**
- Create variable with `sensitive = true`
- Create resource using sensitive variable
- Check terraform.tfstate file
- Verify sensitive value appears in state (unencrypted)
- **Success Criteria:** Understand that sensitive flag only hides from output, not state

## Exercise 4: .gitignore for State Files
**Difficulty:** Easy
**Task:** Ensure state files are excluded from git.
**Steps:**
- Create .gitignore in project
- Add terraform state files
- Add terraform cache directory
- Commit .gitignore
- Verify .tfstate files are not tracked
- **Success Criteria:** Git status shows .tfstate files ignored

## Exercise 5: Create S3 Backend Bucket
**Difficulty:** Medium
**Task:** Create S3 bucket suitable for state storage.
**Steps:**
- Create S3 bucket with unique name
- Enable versioning on bucket
- Enable server-side encryption (AES256)
- Block public access
- Output bucket name
- **Success Criteria:** Bucket has versioning and encryption enabled

## Exercise 6: Setup DynamoDB State Lock
**Difficulty:** Medium
**Task:** Create DynamoDB table for state locking.
**Steps:**
- Create DynamoDB table named "terraform-lock"
- Set hash key to "LockID" (string type)
- Use on-demand billing mode
- Verify table is active
- **Success Criteria:** Table created and ready for use

## Exercise 7: Configure S3 Backend
**Difficulty:** Medium
**Task:** Migrate Terraform state to S3 backend.
**Steps:**
- Create terraform block with S3 backend configuration
- Specify bucket, key path, region, encryption
- Add dynamodb_table for locking
- Run `terraform init` to migrate state
- Verify state moved to S3
- **Success Criteria:** `terraform state list` works with remote state

## Exercise 8: State Lock Testing
**Difficulty:** Medium
**Task:** Verify state locking prevents concurrent modifications.
**Steps:**
- Configure S3 backend with DynamoDB locking
- Create simple resource
- Simulate lock by running apply in one terminal
- Try running apply in second terminal (before first finishes)
- Observe locking behavior
- **Success Criteria:** Second terminal waits for lock to be released

## Exercise 9: Backup and Restore State
**Difficulty:** Medium
**Task:** Create manual state backup and demonstrate restore.
**Steps:**
- Copy terraform.tfstate to terraform.tfstate.backup
- Make a change to infrastructure
- Run terraform apply
- Restore from backup file
- Verify state rolled back
- **Success Criteria:** State successfully backed up and restored

## Exercise 10: State File Troubleshooting
**Difficulty:** Medium
**Task:** Fix common state issues.
**Steps:**
- Create 2 resources with terraform
- Manually delete one resource in AWS Console
- Run `terraform plan` and observe state mismatch
- Run `terraform refresh` to sync
- Create another resource, then manually delete it
- Use `terraform state rm` to remove from state
- **Success Criteria:** State correctly reflects AWS reality after corrections

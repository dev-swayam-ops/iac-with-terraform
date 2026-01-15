# Exercises: Setup and Tooling

## Exercise 1: Install Terraform
**Difficulty:** Easy
**Task:** Install Terraform on your machine and verify the version is 1.0 or higher.
**Steps:**
- Download from terraform.io or use a package manager
- Run `terraform version` to verify
- **Success Criteria:** Version output shows v1.0+

## Exercise 2: Install AWS CLI
**Difficulty:** Easy
**Task:** Install AWS CLI v2 and confirm installation.
**Steps:**
- Use your OS package manager or download from AWS
- Run `aws --version`
- **Success Criteria:** Output shows aws-cli/2.x

## Exercise 3: Create AWS IAM User
**Difficulty:** Easy
**Task:** Create a new IAM user in AWS Console for Terraform access.
**Steps:**
- Login to AWS Console
- Go to IAM → Users → Create User
- Attach AdministratorAccess policy (for learning only)
- Generate access keys
- **Success Criteria:** You have Access Key ID and Secret Access Key

## Exercise 4: Configure AWS Credentials
**Difficulty:** Easy
**Task:** Configure AWS credentials on your machine using `aws configure`.
**Steps:**
- Run `aws configure`
- Enter your Access Key ID and Secret
- Set default region to `us-east-1`
- Set output format to `json`
- **Success Criteria:** `aws sts get-caller-identity` returns your account info

## Exercise 5: Verify AWS Permissions
**Difficulty:** Easy
**Task:** Confirm your AWS credentials work and have necessary permissions.
**Steps:**
- Run `aws ec2 describe-instances`
- Run `aws s3 ls`
- **Success Criteria:** Both commands execute without "Access Denied" errors

## Exercise 6: Create Project Directory Structure
**Difficulty:** Easy
**Task:** Create a directory structure for your Terraform projects.
**Steps:**
- Create folder: `~/terraform-learning/`
- Inside that, create: `01-first-instance`, `02-security-groups`, `03-vpc`
- **Success Criteria:** Folder structure exists as described

## Exercise 7: Install Text Editor Extensions
**Difficulty:** Medium
**Task:** Install Terraform support in your code editor.
**Steps:**
- If using VS Code: Install "Terraform" extension by HashiCorp
- If using another editor: Install equivalent Terraform syntax highlighting
- **Success Criteria:** .tf files show syntax highlighting

## Exercise 8: Set Up Git Repository
**Difficulty:** Medium
**Task:** Initialize a Git repository for version control of your Terraform code.
**Steps:**
- Navigate to `~/terraform-learning/`
- Run `git init`
- Create `.gitignore` with: `*.tfstate`, `*.tfstate.*`, `.terraform/`
- Commit with message "Initial commit: Setup Terraform project"
- **Success Criteria:** `.git/` folder exists and first commit is recorded

## Exercise 9: Test Multiple AWS Profiles
**Difficulty:** Medium
**Task:** Create and switch between multiple AWS credential profiles.
**Steps:**
- Run `aws configure --profile dev`
- Enter different credentials for a "dev" profile
- Test: `aws sts get-caller-identity --profile dev`
- Test: `aws sts get-caller-identity` (default profile)
- **Success Criteria:** Both commands return different AWS account info

## Exercise 10: Document Your Setup
**Difficulty:** Medium
**Task:** Create a setup documentation file for your team.
**Steps:**
- Create file: `SETUP.md` in your project root
- Document: OS, Terraform version, AWS CLI version, editor used
- List installed extensions/plugins
- Include quick-start command for new team members
- **Success Criteria:** File exists with complete setup information

# Solutions: Setup and Tooling

## Solution 1: Install Terraform
**Command:**
```bash
# macOS using Homebrew
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Linux (Ubuntu/Debian)
wget https://releases.hashicorp.com/terraform/1.5.0/terraform_1.5.0_linux_amd64.zip
unzip terraform_1.5.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/

# Verify
terraform version
```
**Explanation:** Terraform binary must be in your PATH. Most package managers handle this automatically.

## Solution 2: Install AWS CLI
**Command:**
```bash
# macOS
brew install awscli

# Windows (PowerShell as Admin)
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Verify
aws --version
```
**Explanation:** AWS CLI v2 is the current recommended version. Installation varies by OS.

## Solution 3: Create AWS IAM User
**Steps:**
1. Go to AWS Console → IAM → Users
2. Click "Create user" → Enter name (e.g., "terraform-user")
3. Click "Next" → Select "Attach policies directly"
4. Search for "AdministratorAccess" → Select it
5. Click "Create user"
6. Open user details → "Security credentials" tab
7. Click "Create access key" → Choose "Command Line Interface"
8. Save the Access Key ID and Secret Access Key

**Note:** For production, use least-privilege IAM policies, not AdministratorAccess.

## Solution 4: Configure AWS Credentials
**Command:**
```bash
aws configure

# Interactive prompts:
# AWS Access Key ID: AKIAIOSFODNN7EXAMPLE
# AWS Secret Access Key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
# Default region name: us-east-1
# Default output format: json

# Verify configuration
aws sts get-caller-identity
```
**Explanation:** `aws configure` creates `~/.aws/credentials` and `~/.aws/config` files. Terraform reads these automatically.

## Solution 5: Verify AWS Permissions
**Command:**
```bash
# List EC2 instances (tests EC2 permissions)
aws ec2 describe-instances --output table

# List S3 buckets (tests S3 permissions)
aws s3 ls

# Check IAM user details
aws iam get-user

# Check if user can assume roles
aws sts assume-role --role-arn arn:aws:iam::ACCOUNT:role/ROLE-NAME --role-session-name test
```
**Explanation:** These commands verify that your credentials work and you have basic AWS service permissions.

## Solution 6: Create Project Directory Structure
**Command:**
```bash
# Create main project directory
mkdir -p ~/terraform-learning
cd ~/terraform-learning

# Create subdirectories
mkdir -p 01-first-instance
mkdir -p 02-security-groups
mkdir -p 03-vpc

# Verify structure
tree ~/terraform-learning
# OR on Windows:
# dir /s ~/terraform-learning
```
**Explanation:** Organizing by topic makes it easier to follow course modules and avoid accidental file overwrites.

## Solution 7: Install Text Editor Extensions
**VS Code:**
```bash
# Install Terraform extension from marketplace
# Go to Extensions (Ctrl+Shift+X) → Search "Terraform" → Install by HashiCorp
```

**Command line (VS Code):**
```bash
code --install-extension HashiCorp.terraform
```

**Explanation:** Syntax highlighting and linting help catch errors early. HashiCorp's official extension includes HCL2 support.

## Solution 8: Set Up Git Repository
**Command:**
```bash
cd ~/terraform-learning

# Initialize git
git init

# Create .gitignore
cat > .gitignore << EOF
*.tfstate
*.tfstate.*
.terraform/
.terraform.lock.hcl
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
.DS_Store
EOF

# Stage and commit
git add .gitignore
git commit -m "Initial commit: Setup Terraform project structure"

# Verify
git log
```
**Explanation:** The .gitignore prevents accidentally committing sensitive state files or local Terraform cache.

## Solution 9: Test Multiple AWS Profiles
**Command:**
```bash
# Configure dev profile with different credentials
aws configure --profile dev
# Enter different AWS Access Key ID, Secret, and region

# Test default profile
aws sts get-caller-identity
# Output: Account A

# Test dev profile
aws sts get-caller-identity --profile dev
# Output: Account B (different)

# List all configured profiles
cat ~/.aws/credentials

# Set default profile for a session
export AWS_PROFILE=dev
aws sts get-caller-identity
```
**Explanation:** Multiple profiles let you switch between AWS accounts. Terraform can use profiles via `provider "aws" { profile = "dev" }`.

## Solution 10: Document Your Setup
**File: SETUP.md**
```markdown
# Setup Documentation

## System Information
- **OS:** macOS 13.2
- **Terraform Version:** 1.5.0
- **AWS CLI Version:** 2.13.0
- **Editor:** VS Code

## Installation Steps
1. Install Terraform using Homebrew
2. Install AWS CLI v2
3. Run `aws configure` with IAM credentials
4. Verify with `terraform version` and `aws sts get-caller-identity`

## Installed VS Code Extensions
- HashiCorp.terraform
- ms-vscode.makefile-tools

## Quick Start for Team Members
\`\`\`bash
git clone <repo>
cd terraform-learning
aws configure
terraform init
\`\`\`

## AWS Profile Configuration
- Default profile: production
- Dev profile: development

## Troubleshooting
- If `terraform: command not found`, add /usr/local/bin to PATH
- If credentials fail, run `aws configure` again
```

**Command to create:**
```bash
cat > SETUP.md << 'EOF'
# Setup Documentation
...content...
EOF
```

**Explanation:** Good documentation helps onboard new team members and documents your environment for reproducibility.

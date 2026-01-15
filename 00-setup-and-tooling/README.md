# 00 - Setup and Tooling

## What You'll Learn
- How to install Terraform on your system
- Setting up the required tools and dependencies (Git, AWS CLI, editor)
- Configuring AWS credentials for Terraform
- Verifying your installation
- Understanding the Terraform workflow

## Prerequisites
- Windows/Linux/Mac OS with admin access
- Basic command-line familiarity
- AWS account (free tier acceptable)
- Internet connection for downloads

## Key Concepts
- **Terraform**: Infrastructure as Code tool for provisioning cloud resources
- **Provider**: AWS, Azure, GCP - the cloud platform you'll manage
- **State File**: Tracks your infrastructure - critical for Terraform
- **IaC (Infrastructure as Code)**: Managing infrastructure through code instead of UI

## Hands-on Lab: Complete Setup

### Step 1: Install Terraform
```bash
# Download and verify (macOS example)
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Verify installation
terraform version
```

**Expected Output:**
```
Terraform v1.5.0
on darwin_amd64
```

### Step 2: Install AWS CLI
```bash
# macOS
brew install awscli

# Windows (via chocolatey)
choco install awscli

# Verify
aws --version
```

**Expected Output:**
```
aws-cli/2.13.0 Python/3.11.0 Darwin/22.6.0
```

### Step 3: Configure AWS Credentials
```bash
aws configure

# You'll be prompted for:
# AWS Access Key ID: [Your Key]
# AWS Secret Access Key: [Your Secret]
# Default region name: us-east-1
# Default output format: json
```

### Step 4: Verify Complete Setup
```bash
terraform version
aws sts get-caller-identity
```

**Expected Output:**
```json
{
    "UserId": "AIDAJ12345ABCDEFG",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-user"
}
```

## Validation
✅ All tools installed
✅ AWS credentials configured
✅ Can run `terraform version`
✅ Can run `aws sts get-caller-identity`

## Cleanup
No resources to clean up for this module (setup only).

## Common Mistakes
1. **Not verifying credentials** - Always run `aws sts get-caller-identity`
2. **Wrong region in config** - AWS CLI might default to wrong region
3. **Mixing AWS profiles** - Ensure correct AWS_PROFILE is set
4. **Old Terraform version** - Upgrade to latest for best experience

## Troubleshooting
| Issue | Solution |
|-------|----------|
| `terraform: command not found` | Add Terraform to PATH or reinstall |
| `Unable to locate credentials` | Run `aws configure` with valid keys |
| `Access Denied` error | Check IAM permissions, not just credentials |

## Next Steps
→ Move to **01-terraform-basics** to write your first configuration!

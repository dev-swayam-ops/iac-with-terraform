# Cheatsheet: Setup and Tooling

## Installation Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `brew install hashicorp/tap/terraform` | Install Terraform (macOS) | `brew install hashicorp/tap/terraform` |
| `terraform version` | Check Terraform version | `terraform version` |
| `brew install awscli` | Install AWS CLI (macOS) | `brew install awscli` |
| `aws --version` | Check AWS CLI version | `aws --version` |
| `aws configure` | Set up AWS credentials | `aws configure` |
| `aws configure --profile dev` | Create named AWS profile | `aws configure --profile dev` |

## AWS Credential Management

| Command | Purpose | Example |
|---------|---------|---------|
| `aws sts get-caller-identity` | Verify AWS credentials | `aws sts get-caller-identity` |
| `aws sts get-caller-identity --profile dev` | Check specific profile | `aws sts get-caller-identity --profile dev` |
| `cat ~/.aws/credentials` | View all profiles | `cat ~/.aws/credentials` |
| `export AWS_PROFILE=dev` | Set default profile for session | `export AWS_PROFILE=dev` |
| `aws ec2 describe-instances` | Test EC2 permissions | `aws ec2 describe-instances` |
| `aws s3 ls` | Test S3 permissions | `aws s3 ls` |

## Project Setup

| Command | Purpose | Example |
|---------|---------|---------|
| `mkdir -p ~/terraform-learning` | Create project directory | `mkdir -p ~/terraform-learning` |
| `git init` | Initialize Git repo | `git init` |
| `git add .` | Stage files | `git add .` |
| `git commit -m "msg"` | Commit changes | `git commit -m "Initial setup"` |
| `tree -L 2` | View directory structure | `tree -L 2` |

## Path Setup

| Variable | Purpose | Example |
|----------|---------|---------|
| `PATH` | System command lookup path | `echo $PATH` |
| `~/.aws/credentials` | AWS credentials file location | `cat ~/.aws/credentials` |
| `~/.aws/config` | AWS config file location | `cat ~/.aws/config` |

## Quick Reference

**Min. Requirements:**
- Terraform v1.0+
- AWS CLI v2
- AWS IAM user with programmatic access
- Configured credentials

**Check Installation:**
```bash
terraform version && aws --version && aws sts get-caller-identity
```

**Reset AWS Credentials (if compromised):**
```bash
rm ~/.aws/credentials ~/.aws/config
aws configure
```

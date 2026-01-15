# Exercises: Terraform Basics

## Exercise 1: Initialize First Project
**Difficulty:** Easy
**Task:** Create and initialize a new Terraform project.
**Steps:**
- Create directory `~/terraform-learning/ex-1-init`
- Run `terraform init`
- Check for `.terraform/` directory
- **Success Criteria:** `.terraform/` exists and no errors

## Exercise 2: Create Simple Provider Configuration
**Difficulty:** Easy
**Task:** Create a terraform block specifying AWS provider.
**Steps:**
- Create `main.tf` with provider block
- Add `terraform.required_providers` block for AWS
- Set region to "us-east-1"
- **Success Criteria:** `terraform validate` passes without errors

## Exercise 3: Create an S3 Bucket
**Difficulty:** Easy
**Task:** Define and create an S3 bucket resource.
**Steps:**
- Add `aws_s3_bucket` resource named "my_bucket"
- Set bucket name to unique value (add timestamp/random)
- Add tags: Name and Environment
- Run `terraform plan` and `terraform apply`
- **Success Criteria:** S3 bucket appears in AWS Console

## Exercise 4: Add Input Variables
**Difficulty:** Easy
**Task:** Refactor resource to use input variables instead of hardcoded values.
**Steps:**
- Create `variables.tf`
- Add variable for bucket name, region, environment
- Use variables in resource definition
- Test with different variable values
- **Success Criteria:** Variables work and resource behavior changes with different values

## Exercise 5: Create Output Values
**Difficulty:** Easy
**Task:** Define outputs to display resource information.
**Steps:**
- Create `outputs.tf`
- Add outputs for: bucket ID, bucket region, bucket ARN
- Run `terraform apply` and view output values
- **Success Criteria:** All outputs display correctly after apply

## Exercise 6: Create EC2 Instance with Variables
**Difficulty:** Medium
**Task:** Create an EC2 instance using input variables.
**Steps:**
- Add variable: instance_type (default: t2.micro)
- Add variable: instance_name (default: "MyInstance")
- Create `aws_instance` resource using latest Amazon Linux AMI
- Add tags using instance_name variable
- Add outputs for instance ID and public IP
- **Success Criteria:** Instance creates and outputs show correct values

## Exercise 7: Use Data Sources
**Difficulty:** Medium
**Task:** Query existing AWS data instead of hardcoding values.
**Steps:**
- Use `data.aws_ami` to get latest Amazon Linux 2 AMI
- Use `data.aws_availability_zones` to get available zones
- Reference data in resource
- Run `terraform plan` to see resolved values
- **Success Criteria:** Plan shows actual AMI ID and zones, not variables

## Exercise 8: Create Multiple Resources
**Difficulty:** Medium
**Task:** Create VPC, subnet, security group, and EC2 instance together.
**Steps:**
- Create `aws_vpc` with CIDR 10.0.0.0/16
- Create `aws_subnet` with CIDR 10.0.1.0/24
- Create `aws_security_group` allowing SSH (port 22)
- Create `aws_instance` in subnet using security group
- Add outputs for VPC ID, subnet ID, instance public IP
- **Success Criteria:** All resources created and connected properly

## Exercise 9: Import Existing Resource
**Difficulty:** Medium
**Task:** Import an AWS resource into Terraform state.
**Steps:**
- Create an EC2 instance manually via AWS Console
- Define resource in Terraform (without creating it)
- Run `terraform import aws_instance.existing <instance-id>`
- Run `terraform plan` to verify state is in sync
- **Success Criteria:** Existing resource now managed by Terraform

## Exercise 10: Organize Code with Separate Files
**Difficulty:** Medium
**Task:** Refactor single file into well-organized structure.
**Steps:**
- Create structure: main.tf, variables.tf, outputs.tf, vpc.tf, ec2.tf
- Move provider config to main.tf
- Move variables to variables.tf
- Move outputs to outputs.tf
- Split resource definitions by topic (vpc.tf, ec2.tf)
- Run `terraform plan` and verify no changes
- **Success Criteria:** Code organized with no functional changes from plan

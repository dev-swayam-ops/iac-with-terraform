# Exercises: Modules and Reusability

## Exercise 1: Create Simple Module
**Difficulty:** Easy
**Task:** Create a basic S3 bucket module.
**Steps:**
- Create directory: modules/s3_bucket
- Define variable: bucket_name, environment
- Create aws_s3_bucket resource
- Add 3 outputs: bucket_id, bucket_arn, bucket_region
- **Success Criteria:** Module structure valid, terraform validate passes

## Exercise 2: Module with Variable Validation
**Difficulty:** Easy
**Task:** Add validation rules to module variables.
**Steps:**
- Create module: modules/compute
- Add variable: instance_type with validation (t2.micro, t2.small, t2.medium only)
- Add variable: environment with validation (dev, staging, prod)
- Create EC2 instance using variables
- **Success Criteria:** Invalid values rejected with custom error

## Exercise 3: Call Local Module
**Difficulty:** Easy
**Task:** Create root configuration calling local module.
**Steps:**
- Use s3_bucket module from Exercise 1
- Create 2 instances: one for dev, one for prod
- Pass different variables to each
- Define root outputs for both bucket IDs
- **Success Criteria:** terraform apply creates 2 buckets with different names

## Exercise 4: Module with Outputs
**Difficulty:** Easy
**Task:** Export multiple outputs from module.
**Steps:**
- Create module: modules/network
- Create VPC, subnet, security group
- Export 4 outputs: vpc_id, subnet_id, sg_id, sg_name
- Call module in root and reference all outputs
- Create EC2 instance in subnet with security group
- **Success Criteria:** All outputs accessible from root, EC2 placed correctly

## Exercise 5: Module with Optional Variables
**Difficulty:** Medium
**Task:** Create module with optional variables using defaults.
**Steps:**
- Create module: modules/database
- Add variables: db_name (required), instance_class (optional, t3.micro), storage (optional, 20)
- Variables should have useful defaults
- Call module 2 times: one with all params, one with defaults
- **Success Criteria:** Both instances created, one with custom specs

## Exercise 6: Nested Modules
**Difficulty:** Medium
**Task:** Create module that calls another module.
**Steps:**
- Create base module: modules/vpc (VPC + subnet)
- Create parent module: modules/network_with_security (calls vpc module + creates SG)
- Parent module customizes both vpc and security group
- Call parent module from root
- **Success Criteria:** terraform plan shows nested module resources in order

## Exercise 7: Module from Terraform Registry
**Difficulty:** Medium
**Task:** Use public module from registry.terraform.io
**Steps:**
- Find: hashicorp/consul/aws module on registry
- Use in root configuration with source: registry URL
- Pass required variables (datacenter, environment)
- Define module outputs
- **Success Criteria:** terraform init downloads module, plan succeeds

## Exercise 8: Reusable Module Library
**Difficulty:** Medium
**Task:** Create library with 3 reusable modules.
**Steps:**
- Create modules/web_server (EC2 with security group)
- Create modules/storage (S3 + SNS notifications)
- Create modules/monitoring (CloudWatch alarms)
- Call all 3 from root with shared tags
- **Success Criteria:** All 3 modules instantiated, resources created

## Exercise 9: Module Documentation
**Difficulty:** Medium
**Task:** Add README to module for team usage.
**Steps:**
- Create module: modules/app_tier
- Create modules/app_tier/README.md with:
  - Module description
  - Required and optional variables table
  - Outputs table
  - Example usage
- **Success Criteria:** README complete with all sections

## Exercise 10: Module Versioning Pattern
**Difficulty:** Medium
**Task:** Create versioned module structure.
**Steps:**
- Create directory: modules/lambda_function/v1
- Add main.tf, variables.tf, outputs.tf for Lambda function
- Create modules/lambda_function/v2 with enhanced features
- Call v1 and v2 from root configuration
- Verify both work without conflict
- **Success Criteria:** Both versions coexist and function correctly

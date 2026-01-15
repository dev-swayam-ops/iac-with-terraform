# Exercises: Networking (VPC Modules)

## Exercise 1: Create Basic VPC Module
**Difficulty:** Easy
**Task:** Build reusable VPC module with configurable CIDR.
**Steps:**
- Create module: modules/vpc
- Define variable: vpc_cidr, environment
- Create aws_vpc resource
- Add output: vpc_id
- Call module from root with different CIDR blocks
- **Success Criteria:** Multiple VPCs created with different CIDRs

## Exercise 2: Add Subnets to VPC Module
**Difficulty:** Easy
**Task:** Extend module with public and private subnets.
**Steps:**
- Add to vpc module: aws_subnet (2 public, 2 private)
- Use cidrsubnet() to calculate subnet CIDRs
- Distribute across 2 availability zones
- Map public IPs only on public subnets
- **Success Criteria:** terraform plan shows 4 subnets created

## Exercise 3: Create Internet Gateway and Routes
**Difficulty:** Easy
**Task:** Add IGW and public route table to module.
**Steps:**
- Add aws_internet_gateway resource
- Create aws_route_table with route to IGW
- Associate route table to public subnets
- Verify route to 0.0.0.0/0 exists
- **Success Criteria:** Public subnets route to IGW

## Exercise 4: Implement NAT Gateway
**Difficulty:** Medium
**Task:** Add NAT Gateway for private subnet outbound access.
**Steps:**
- Create Elastic IP for NAT Gateway
- Create NAT Gateway in public subnet
- Create private route table with NAT Gateway route
- Associate to private subnets
- Add variable to enable/disable NAT
- **Success Criteria:** Private instances can reach internet via NAT

## Exercise 5: Module with Optional Components
**Difficulty:** Medium
**Task:** Make VPC module flexible with optional features.
**Steps:**
- Add variable: enable_nat_gateway (boolean, default true)
- Use count to conditionally create NAT resources
- Add variable: enable_flow_logs (boolean)
- Conditionally create flow logs S3 bucket
- **Success Criteria:** Module works with/without NAT

## Exercise 6: Multi-Environment Module Usage
**Difficulty:** Medium
**Task:** Use same module for dev, staging, prod environments.
**Steps:**
- Call vpc module 3 times: dev (10.0.0.0/16), staging (10.1.0.0/16), prod (10.2.0.0/16)
- Pass environment variable for each
- Use local.common_tags for all environments
- Output VPC IDs for each environment
- **Success Criteria:** 3 separate VPCs with correct CIDRs

## Exercise 7: Network ACLs Configuration
**Difficulty:** Medium
**Task:** Add Network ACLs to vpc module.
**Steps:**
- Create aws_network_acl for public subnets
- Add rules: allow HTTP (80), HTTPS (443) inbound
- Create aws_network_acl for private subnets
- Add rules: allow traffic from public subnets
- **Success Criteria:** NACL rules appear in AWS Console

## Exercise 8: VPC with Secondary CIDR
**Difficulty:** Medium
**Task:** Add secondary CIDR block to VPC module.
**Steps:**
- Add variable: secondary_cidr (optional)
- Use aws_vpc_ipv4_cidr_block_association
- Create subnet in secondary CIDR
- Update outputs to include secondary CIDR info
- **Success Criteria:** VPC has primary + secondary CIDR blocks

## Exercise 9: Create Reusable Networking Module Library
**Difficulty:** Medium
**Task:** Build module library with VPC, subnets, gateways.
**Steps:**
- Create modules/vpc (core VPC infrastructure)
- Create modules/vpc_endpoints (for service access)
- Create modules/security (network ACLs + security groups)
- Compose all 3 in root configuration
- **Success Criteria:** All modules work together

## Exercise 10: Module with Data Sources
**Difficulty:** Medium
**Task:** Enhance module with AWS data sources.
**Steps:**
- Add data source: aws_availability_zones (available)
- Use in subnet creation for dynamic AZ selection
- Add data source: aws_ami (latest Amazon Linux)
- Add variable for instance count
- Output subnets and AZs used
- **Success Criteria:** Subnets created in available AZs

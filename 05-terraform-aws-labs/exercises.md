# Exercises: Terraform AWS Labs

## Exercise 1: VPC with Public Subnet
**Difficulty:** Easy
**Task:** Create VPC and public subnet with internet access.
**Steps:**
- Create VPC with CIDR 10.0.0.0/16
- Create public subnet with CIDR 10.0.1.0/24
- Create Internet Gateway and attach to VPC
- Create route table allowing 0.0.0.0/0 to IGW
- Output VPC ID, subnet ID, IGW ID
- **Success Criteria:** VPC accessible from internet

## Exercise 2: Security Groups
**Difficulty:** Easy
**Task:** Create security groups with proper ingress/egress rules.
**Steps:**
- Create SG allowing SSH (port 22) from admin CIDR only
- Create SG allowing HTTP (port 80) and HTTPS (port 443) from anywhere
- Create SG for database allowing MySQL (3306) from app SG
- All should have unrestricted egress
- **Success Criteria:** Rules visible in AWS Console

## Exercise 3: EC2 Instance Launch
**Difficulty:** Easy
**Task:** Launch EC2 instance with web server.
**Steps:**
- Use latest Amazon Linux 2 AMI
- Set instance type to t2.micro
- Attach web security group
- Add user_data to install and start Apache
- Assign public IP
- Output public IP and instance ID
- **Success Criteria:** SSH into instance, curl localhost returns HTML

## Exercise 4: Multiple EC2 Instances
**Difficulty:** Medium
**Task:** Launch multiple instances with count meta-argument.
**Steps:**
- Create 3 web server instances in same subnet
- Name each: web-1, web-2, web-3
- All share same security group
- Use count.index in naming
- Output all instance IDs as list
- **Success Criteria:** 3 instances created with sequential names

## Exercise 5: Application Load Balancer
**Difficulty:** Medium
**Task:** Create ALB in front of EC2 instances.
**Steps:**
- Create 2 EC2 instances in public subnet
- Create ALB in same VPC
- Create target group pointing to instances
- Create listener for HTTP traffic
- Output ALB DNS name
- **Success Criteria:** ALB distributes traffic to both instances

## Exercise 6: RDS MySQL Database
**Difficulty:** Medium
**Task:** Create managed RDS MySQL database.
**Steps:**
- Create private subnet for database (10.0.2.0/24)
- Create DB subnet group with 2 subnets
- Create security group allowing MySQL from app SG
- Create RDS instance: db.t3.micro, 20GB storage
- Enable backups and monitoring
- Output endpoint and database name
- **Success Criteria:** Database accessible from EC2 instance

## Exercise 7: S3 Bucket Configuration
**Difficulty:** Medium
**Task:** Create S3 bucket with proper security settings.
**Steps:**
- Create S3 bucket with unique name
- Enable versioning for data protection
- Enable server-side encryption (AES256)
- Block public access (all options)
- Create bucket policy for VPC endpoint access only
- Output bucket name and ARN
- **Success Criteria:** Bucket not publicly accessible, versioning enabled

## Exercise 8: IAM Role for EC2
**Difficulty:** Medium
**Task:** Create IAM role allowing EC2 to access S3.
**Steps:**
- Create IAM role for EC2 service
- Attach inline policy: S3 read-only on specific bucket
- Create instance profile
- Attach to EC2 instance
- Test access from instance using AWS CLI
- **Success Criteria:** `aws s3 ls bucket-name` succeeds from instance

## Exercise 9: Auto Scaling Group
**Difficulty:** Medium
**Task:** Create Auto Scaling Group with health checks.
**Steps:**
- Create launch template with web server config
- Create Auto Scaling Group: min 2, max 5, desired 3
- Attach to target group from ALB
- Set health check to ELB
- Output ASG name and current instance count
- **Success Criteria:** ASG creates instances matching desired count

## Exercise 10: Complete 3-Tier Architecture
**Difficulty:** Medium
**Task:** Deploy web, app, and database tiers.
**Steps:**
- Create VPC with 3 subnets (web, app, db)
- Web tier: ALB + 2 EC2 instances
- App tier: 2 EC2 instances (no public IP) 
- Database tier: RDS MySQL instance
- Security groups restrict traffic between tiers
- IAM roles for EC2 services
- Output all tier endpoints
- **Success Criteria:** Web accessible via ALB, RDS accessible from app tier

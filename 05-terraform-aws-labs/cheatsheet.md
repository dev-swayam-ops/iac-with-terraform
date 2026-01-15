# Cheatsheet: Terraform AWS Labs

## AWS Resource Quick Reference

### VPC & Networking

| Resource | Terraform Type | Purpose | Key Attributes |
|----------|----------------|---------|----------------|
| VPC | `aws_vpc` | Virtual network | cidr_block, enable_dns_hostnames |
| Subnet | `aws_subnet` | Network segment | vpc_id, cidr_block, availability_zone |
| Internet Gateway | `aws_internet_gateway` | Internet access | vpc_id |
| Route Table | `aws_route_table` | Traffic routing | vpc_id, routes |
| Route Table Assoc. | `aws_route_table_association` | Apply routes to subnet | subnet_id, route_table_id |
| Security Group | `aws_security_group` | Firewall rules | vpc_id, ingress, egress |

### Compute

| Resource | Terraform Type | Purpose | Key Attributes |
|----------|----------------|---------|----------------|
| EC2 Instance | `aws_instance` | Virtual machine | ami, instance_type, subnet_id, user_data |
| AMI (Data) | `data.aws_ami` | Get latest image | owners, filter |
| Launch Template | `aws_launch_template` | Instance template | image_id, instance_type, user_data |
| Auto Scaling Group | `aws_autoscaling_group` | Auto-scale instances | min_size, max_size, desired_capacity |
| Load Balancer | `aws_lb` | Distribute traffic | load_balancer_type (alb, nlb) |
| Target Group | `aws_lb_target_group` | LB backends | port, protocol, vpc_id |

### Storage

| Resource | Terraform Type | Purpose | Key Attributes |
|----------|----------------|---------|----------------|
| S3 Bucket | `aws_s3_bucket` | Object storage | bucket |
| S3 Versioning | `aws_s3_bucket_versioning` | Version control | versioning_configuration |
| S3 Encryption | `aws_s3_bucket_server_side_encryption_configuration` | Data encryption | rule, sse_algorithm |
| S3 Public Block | `aws_s3_bucket_public_access_block` | Prevent public access | block_public_acls, etc. |
| EBS Volume | `aws_ebs_volume` | Persistent storage | availability_zone, size |

### Database

| Resource | Terraform Type | Purpose | Key Attributes |
|----------|----------------|---------|----------------|
| RDS Instance | `aws_db_instance` | Managed database | allocated_storage, engine, instance_class |
| DB Subnet Group | `aws_db_subnet_group` | DB subnet placement | subnet_ids |
| DynamoDB Table | `aws_dynamodb_table` | NoSQL database | name, billing_mode, hash_key |

### IAM

| Resource | Terraform Type | Purpose | Key Attributes |
|----------|----------------|---------|----------------|
| IAM Role | `aws_iam_role` | Assume role | assume_role_policy |
| IAM Policy | `aws_iam_role_policy` | Permissions | role, policy (JSON) |
| Instance Profile | `aws_iam_instance_profile` | EC2 role attachment | role |

## Common Patterns

### Get Latest AMI
```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}
```

### Security Group with Rules
```hcl
resource "aws_security_group" "web" {
  vpc_id      = aws_vpc.main.id
  description = "Web server"
  
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### EC2 with User Data
```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t2.micro"
  
  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
  EOF
  )
}
```

### Application Load Balancer
```hcl
resource "aws_lb" "main" {
  name               = "web-alb"
  load_balancer_type = "application"
  subnets            = [aws_subnet.pub1.id, aws_subnet.pub2.id]
}

resource "aws_lb_target_group" "web" {
  name     = "web-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id
}

resource "aws_lb_listener" "web" {
  load_balancer_arn = aws_lb.main.arn
  port              = 80
  protocol          = "HTTP"
  
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web.arn
  }
}
```

### RDS Database
```hcl
resource "aws_db_instance" "mysql" {
  allocated_storage    = 20
  engine               = "mysql"
  engine_version       = "8.0"
  instance_class       = "db.t3.micro"
  username             = "admin"
  password             = "password"
  db_subnet_group_name = aws_db_subnet_group.main.name
  
  backup_retention_period = 7
  skip_final_snapshot     = true
}
```

### S3 with Security
```hcl
resource "aws_s3_bucket" "data" {
  bucket = "app-data-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket_versioning" "data" {
  bucket = aws_s3_bucket.data.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "data" {
  bucket = aws_s3_bucket.data.id
  
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

### IAM Role for EC2
```hcl
resource "aws_iam_role" "ec2_role" {
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy" "s3_access" {
  role = aws_iam_role.ec2_role.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = ["s3:*"]
      Resource = ["arn:aws:s3:::bucket-name/*"]
    }]
  })
}

resource "aws_iam_instance_profile" "ec2" {
  role = aws_iam_role.ec2_role.name
}
```

### Auto Scaling Group
```hcl
resource "aws_launch_template" "app" {
  image_id      = data.aws_ami.amazon_linux.id
  instance_type = "t2.micro"
  
  user_data = base64encode("#!/bin/bash\n...")
}

resource "aws_autoscaling_group" "app" {
  name              = "app-asg"
  vpc_zone_identifier = [aws_subnet.pub1.id, aws_subnet.pub2.id]
  
  min_size         = 2
  max_size         = 5
  desired_capacity = 3
  
  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }
}
```

## CIDR Calculation

| Function | Purpose | Example |
|----------|---------|---------|
| `cidrsubnet(prefix, newbits, netnum)` | Calculate subnet CIDR | `cidrsubnet("10.0.0.0/16", 2, 0)` = 10.0.0.0/18 |

## Data Source Reference

| Source | Purpose | Example |
|--------|---------|---------|
| `data.aws_ami` | Get AMI info | Latest Amazon Linux 2 |
| `data.aws_availability_zones` | Get AZs | Available zones in region |
| `data.aws_caller_identity` | Get AWS account | Account ID, ARN |
| `data.aws_vpc` | Query VPC | Filter by ID or CIDR |

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `InvalidParameterValue: Subnet must be in VPC` | Subnet not in VPC | Check subnet vpc_id |
| `InvalidGroupId.NotFound` | SG doesn't exist | Create SG before instance |
| `InvalidSubnetID.NotFound` | Subnet missing | Create subnet first |
| `InstanceLimitExceeded` | Account limit reached | Request limit increase |
| `InsufficientAddressCapacity` | Not enough IPs in subnet | Use larger CIDR block |

## AWS Resource Dependencies

```
VPC
├── Subnet (needs vpc_id)
├── Internet Gateway (needs vpc_id)
├── Security Group (needs vpc_id)
│   └── EC2 Instance (needs sg_id)
├── Route Table (needs vpc_id)
│   └── Route Table Assoc. (needs rt_id, subnet_id)
└── DB Subnet Group (needs subnet_ids)
    └── RDS (needs db_subnet_group_name)
```

## Best Practices

- Always use data sources for AMI IDs (don't hardcode)
- Reference security groups by ID, not name
- Use variables for environment-specific values
- Tag all resources for cost tracking
- Enable S3 versioning and encryption
- Use IAM roles for EC2 instances (not keys)
- Keep security groups minimal (least privilege)
- Use private subnets for databases and internal resources
- Enable RDS backups and multi-AZ for production

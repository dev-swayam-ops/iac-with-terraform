# Solutions: Terraform AWS Labs

## Solution 1: VPC with Public Subnet
**File: main.tf**
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  
  tags = { Name = "main-vpc" }
}

resource "aws_subnet" "public" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "us-east-1a"
  
  tags = { Name = "public-subnet" }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  
  tags = { Name = "main-igw" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  
  route {
    cidr_block      = "0.0.0.0/0"
    gateway_id      = aws_internet_gateway.main.id
  }
  
  tags = { Name = "public-rt" }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

**Outputs:**
```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_id" {
  value = aws_subnet.public.id
}

output "igw_id" {
  value = aws_internet_gateway.main.id
}
```

**Explanation:** IGW provides internet access. Route table directs traffic to IGW. Route table association applies rules to subnet.

## Solution 2: Security Groups
**File: security.tf**
```hcl
# SSH access from admin only
resource "aws_security_group" "admin_ssh" {
  vpc_id      = aws_vpc.main.id
  description = "Allow SSH from admin"
  
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["YOUR_ADMIN_IP/32"]  # Replace with your IP
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = { Name = "admin-ssh" }
}

# Web traffic
resource "aws_security_group" "web" {
  vpc_id      = aws_vpc.main.id
  description = "Allow HTTP and HTTPS"
  
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = { Name = "web" }
}

# Database access from app tier
resource "aws_security_group" "database" {
  vpc_id      = aws_vpc.main.id
  description = "Allow MySQL from app"
  
  ingress {
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  tags = { Name = "database" }
}

resource "aws_security_group" "app" {
  vpc_id      = aws_vpc.main.id
  description = "Application tier"
  
  ingress {
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.web.id]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

**Explanation:** Security groups restrict traffic. Database SG references app SG for source (best practice).

## Solution 3: EC2 Instance Launch
**File: compute.tf**
```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]
  associate_public_ip_address = true
  
  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    systemctl enable httpd
    echo "Web Server Ready" > /var/www/html/index.html
  EOF
  )
  
  tags = { Name = "web-server" }
}
```

**Outputs:**
```hcl
output "public_ip" {
  value = aws_instance.web.public_ip
}

output "instance_id" {
  value = aws_instance.web.id
}
```

**Commands:**
```bash
terraform apply -auto-approve
# Wait 1-2 minutes for instance to boot
curl $(terraform output -raw public_ip)
# Output: Web Server Ready
```

**Explanation:** user_data runs on first boot. Data source gets latest AMI (avoids hardcoding).

## Solution 4: Multiple EC2 Instances
**File: compute.tf**
```hcl
resource "aws_instance" "web" {
  count                   = 3
  ami                     = data.aws_ami.amazon_linux.id
  instance_type           = "t2.micro"
  subnet_id               = aws_subnet.public.id
  vpc_security_group_ids  = [aws_security_group.web.id]
  associate_public_ip_address = true
  
  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    echo "Server ${count.index + 1}" > /var/www/html/index.html
  EOF
  )
  
  tags = { Name = "web-${count.index + 1}" }
}
```

**Outputs:**
```hcl
output "instance_ids" {
  value = aws_instance.web[*].id
}

output "public_ips" {
  value = aws_instance.web[*].public_ip
}
```

**Explanation:** count.index gives 0, 1, 2. Add 1 for human-readable names. Splat [*] collects all values.

## Solution 5: Application Load Balancer
**File: load_balancer.tf**
```hcl
resource "aws_lb" "main" {
  name               = "web-alb"
  internal           = false
  load_balancer_type = "application"
  subnets            = [aws_subnet.public.id, aws_subnet.public_2.id]
  
  tags = { Name = "web-alb" }
}

resource "aws_lb_target_group" "web" {
  name     = "web-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id
  
  health_check {
    healthy_threshold   = 2
    unhealthy_threshold = 2
    timeout             = 3
    interval            = 30
    path                = "/"
    matcher             = "200"
  }
}

resource "aws_lb_target_group_attachment" "web" {
  count            = 2
  target_group_arn = aws_lb_target_group.web.arn
  target_id        = aws_instance.web[count.index].id
  port             = 80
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

# Need second subnet in different AZ for ALB
resource "aws_subnet" "public_2" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = "us-east-1b"
}
```

**Output:**
```hcl
output "alb_dns" {
  value = aws_lb.main.dns_name
}
```

**Explanation:** ALB requires subnets in multiple AZs. Health checks verify instance health. Target group attachment maps instances.

## Solution 6: RDS MySQL Database
**File: database.tf**
```hcl
resource "aws_subnet" "private" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.3.0/24"
  availability_zone = "us-east-1a"
}

resource "aws_db_subnet_group" "main" {
  subnet_ids = [aws_subnet.private.id, aws_subnet.private_2.id]
  
  tags = { Name = "db-subnet-group" }
}

resource "aws_security_group" "rds" {
  vpc_id      = aws_vpc.main.id
  description = "RDS security group"
  
  ingress {
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.web.id]
  }
}

resource "aws_db_instance" "main" {
  allocated_storage       = 20
  db_name                 = "mydb"
  engine                  = "mysql"
  engine_version          = "8.0"
  instance_class          = "db.t3.micro"
  username                = "admin"
  password                = "MyPassword123!"  # Use secrets manager in production
  db_subnet_group_name    = aws_db_subnet_group.main.name
  vpc_security_group_ids  = [aws_security_group.rds.id]
  skip_final_snapshot     = true
  backup_retention_period = 7
  
  tags = { Name = "main-db" }
}
```

**Output:**
```hcl
output "rds_endpoint" {
  value = aws_db_instance.main.endpoint
}
```

**Explanation:** RDS needs DB subnet group in at least 2 AZs. Security group restricts access to specific source.

## Solution 7: S3 Bucket Configuration
**File: storage.tf**
```hcl
resource "aws_s3_bucket" "app_data" {
  bucket = "app-data-${data.aws_caller_identity.current.account_id}"
  
  tags = { Name = "App Data" }
}

resource "aws_s3_bucket_versioning" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "app_data" {
  bucket = aws_s3_bucket.app_data.id
  
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

data "aws_caller_identity" "current" {}
```

**Explanation:** Versioning enables recovery. Encryption adds security. Public access block prevents accidental exposure.

## Solution 8: IAM Role for EC2
**File: iam.tf**
```hcl
resource "aws_iam_role" "ec2_s3_role" {
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "ec2.amazonaws.com"
      }
    }]
  })
  
  tags = { Name = "ec2-s3-role" }
}

resource "aws_iam_role_policy" "s3_read" {
  role = aws_iam_role.ec2_s3_role.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = ["s3:GetObject", "s3:ListBucket"]
      Resource = [
        aws_s3_bucket.app_data.arn,
        "${aws_s3_bucket.app_data.arn}/*"
      ]
    }]
  })
}

resource "aws_iam_instance_profile" "ec2" {
  role = aws_iam_role.ec2_s3_role.name
}

# Attach to EC2 instance
resource "aws_instance" "app" {
  # ... other config
  iam_instance_profile = aws_iam_instance_profile.ec2.name
}
```

**Explanation:** IAM role with S3 policy. Instance profile connects role to EC2. EC2 uses role credentials for S3 access.

## Solution 9: Auto Scaling Group
**File: autoscaling.tf**
```hcl
resource "aws_launch_template" "web" {
  image_id      = data.aws_ami.amazon_linux.id
  instance_type = "t2.micro"
  
  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    echo "Server $(hostname)" > /var/www/html/index.html
  EOF
  )
  
  tag_specifications {
    resource_type = "instance"
    tags = { Name = "asg-instance" }
  }
}

resource "aws_autoscaling_group" "web" {
  name                = "web-asg"
  vpc_zone_identifier = [aws_subnet.public.id, aws_subnet.public_2.id]
  target_group_arns   = [aws_lb_target_group.web.arn]
  health_check_type   = "ELB"
  health_check_grace_period = 300
  
  min_size         = 2
  max_size         = 5
  desired_capacity = 3
  
  launch_template {
    id      = aws_launch_template.web.id
    version = "$Latest"
  }
}
```

**Output:**
```hcl
output "asg_name" {
  value = aws_autoscaling_group.web.name
}

output "desired_count" {
  value = aws_autoscaling_group.web.desired_capacity
}
```

**Explanation:** Launch template defines instance config. ASG manages desired capacity, adding/removing instances automatically.

## Solution 10: Complete 3-Tier Architecture
Create modular approach:

**modules/vpc/main.tf** - VPC with 3 subnets
**modules/web/main.tf** - ALB + Web instances
**modules/app/main.tf** - App tier instances
**modules/db/main.tf** - RDS database

**Root main.tf:**
```hcl
module "vpc" {
  source = "./modules/vpc"
}

module "web" {
  source     = "./modules/web"
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.subnet_ids
}

module "app" {
  source     = "./modules/app"
  vpc_id     = module.vpc.vpc_id
  subnet_ids = [module.vpc.app_subnet_id]
  web_sg_id  = module.web.security_group_id
}

module "db" {
  source            = "./modules/db"
  vpc_id            = module.vpc.vpc_id
  db_subnet_ids     = [module.vpc.db_subnet_id]
  app_security_group_id = module.app.security_group_id
}
```

**Explanation:** Modular approach separates concerns. Each tier independently defined. Outputs connect layers.

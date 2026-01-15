# Module 14: Solutions - Troubleshooting and Debugging

## Solution 1: Enable Debug Logging

### Steps
```bash
# Create simple configuration
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "example" {
  bucket = "debug-test-${random_id.bucket_suffix.hex}"
}

resource "random_id" "bucket_suffix" {
  byte_length = 4
}
EOF

# Initialize
terraform init

# Enable debug logging
export TF_LOG=DEBUG
export TF_LOG_PATH=terraform-debug.log

# Run plan
terraform plan

# Examine logs
cat terraform-debug.log | head -100
grep -i "s3\|bucket" terraform-debug.log | head -20
```

### Key Log Sections
```
[DEBUG] Initializing AWS provider - shows authentication
[DEBUG] API call: s3.CreateBucket - shows AWS API calls
[DEBUG] Resource state: shows resource evaluation
[TRACE] provider.aws: - detailed provider operations
```

### Cleanup
```bash
unset TF_LOG
unset TF_LOG_PATH
rm terraform-debug.log
terraform destroy -auto-approve
```

---

## Solution 2: Diagnose State File Issues

### Steps
```bash
# Create configuration
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "example" {
  bucket = "state-test-bucket-${data.aws_caller_identity.current.account_id}"
}

data "aws_caller_identity" "current" {}
EOF

# Initialize and apply
terraform init
terraform apply -auto-approve

# Verify resource exists in state
terraform state list
# Output: aws_s3_bucket.example

terraform state show aws_s3_bucket.example
# Output: Shows bucket configuration and ID

# Manually delete bucket in AWS
BUCKET=$(terraform state show -json aws_s3_bucket.example | jq -r '.values.bucket')
aws s3 rb s3://${BUCKET} --force

# Now plan shows error
terraform plan 2>&1 | grep -i "error\|error code"
# Output: Error: Error reading S3 Bucket properties

# Refresh state to detect change
terraform refresh

# State still shows deleted resource
terraform state show aws_s3_bucket.example
# Still shows bucket info even though deleted

# Remove from state
terraform state rm aws_s3_bucket.example

# Plan now shows create action
terraform plan
# Output: Plan: 1 to add
```

### Diagnosis Commands
```bash
# View all state resources
terraform state list

# Show specific resource details
terraform state show resource.name

# Check for orphaned resources
terraform state list | while read resource; do
  echo "=== $resource ==="
  terraform state show "$resource" | grep -i "id\|arn"
done

# Validate state consistency
terraform state pull > state-backup.json
```

### Cleanup
```bash
terraform destroy -auto-approve
rm state-backup.json
```

---

## Solution 3: Analyze Provider Errors

### Step 1: Invalid Region Error
```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-invalid-1"  # Invalid region
}

resource "aws_s3_bucket" "example" {
  bucket = "test-bucket"
}
EOF

terraform init
terraform plan 2>&1 | head -20
# Output: Error: Invalid AWS Region: us-invalid-1
```

### Step 2: Invalid Resource Type
```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_invalid_service" "example" {
  name = "test"
}
EOF

terraform validate 2>&1 | head -10
# Output: Error: Invalid resource type
```

### Step 3: Invalid IAM Role
```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_iam_role" "example" {
  name = "test-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
      Action = "sts:AssumeRole"
    }]
  })
}

resource "aws_lambda_function" "example" {
  filename      = "function.zip"
  function_name = "test"
  role          = "arn:aws:iam::123456789012:role/nonexistent"
  handler       = "index.handler"
  runtime       = "python3.11"
}
EOF

terraform plan 2>&1 | grep -i "error\|role"
# Output: Error: InvalidParameterValueException: The role ... does not exist
```

### Step 4: Document Errors
```bash
cat > ERROR_REFERENCE.md << 'EOF'
# Common Provider Errors

## Invalid Region
- Message: "Invalid AWS Region: us-invalid-1"
- Cause: AWS region doesn't exist or typo
- Solution: Check provider region value against valid regions

## Invalid Service
- Message: "Invalid resource type: aws_invalid_service"
- Cause: Resource type not supported by AWS provider
- Solution: Check AWS provider documentation for correct resource name

## Invalid IAM Role
- Message: "InvalidParameterValueException: The role... does not exist"
- Cause: Referenced IAM role not found in AWS account
- Solution: Verify role ARN is correct and role is created first

## Network Error
- Message: "Error: error calling STS GetCallerIdentity"
- Cause: No internet connectivity or AWS endpoint unreachable
- Solution: Check network access, check AWS service endpoints

## Quota Exceeded
- Message: "ServiceQuotaExceededException"
- Cause: Hit service quota limit
- Solution: Request quota increase from AWS

## Authentication Failed
- Message: "InvalidSignatureException"
- Cause: Invalid AWS credentials
- Solution: Check AWS access key and secret key
EOF

cat ERROR_REFERENCE.md
```

### Cleanup
```bash
rm main.tf ERROR_REFERENCE.md
```

---

## Solution 4: Fix Variable Interpolation

### Create Configuration with Errors
```bash
cat > variables.tf << 'EOF'
variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "instance_count" {
  type    = number
  default = 1
}

variable "enable_monitoring" {
  type    = bool
  default = false
}

variable "tags" {
  type = map(string)
  default = {
    Environment = "dev"
    Project     = "demo"
  }
}
EOF

cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

# Error 1: Type mismatch (string expected, number provided)
resource "aws_s3_bucket" "example" {
  bucket = var.instance_count  # WRONG: should be string
}

# Error 2: Missing variable reference
resource "aws_instance" "example" {
  count         = var.instance_count
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = nonexistent_var  # WRONG: undefined variable
}

# Error 3: Typo in interpolation
resource "aws_security_group" "example" {
  name = var.tags[environment]  # WRONG: should use quotes
  
  ingress {
    from_port   = 0
    to_port     = 65535
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
EOF
```

### Identify Errors
```bash
terraform validate 2>&1
# Output shows:
# Error 1: Inappropriate value for attribute "bucket": string required
# Error 2: Reference to undefined variable "nonexistent_var"
# Error 3: Map key must be a quoted string
```

### Fix Configuration
```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

# Fixed: Use string type for bucket name
resource "aws_s3_bucket" "example" {
  bucket = "my-bucket-${var.instance_count}"
}

# Fixed: Use defined variable
resource "aws_instance" "example" {
  count         = var.instance_count
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = var.instance_type
  
  tags = var.tags
}

# Fixed: Use quoted string for map key
resource "aws_security_group" "example" {
  name = var.tags["Environment"]
  
  ingress {
    from_port   = 0
    to_port     = 65535
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
EOF
```

### Verify
```bash
terraform init
terraform validate
# Output: Success! The configuration is valid.

terraform plan
# Output: Shows plan without errors
```

### Cleanup
```bash
rm variables.tf main.tf terraform.lock.hcl
rm -rf .terraform
```

---

## Solution 5: Handle State Lock Issues

### Setup Remote State with Locking
```bash
# Create DynamoDB table for locks
cat > setup-locks.sh << 'EOF'
#!/bin/bash

# Create S3 bucket for state
aws s3 mb s3://tf-state-$(date +%s) \
  --region us-east-1

# Enable versioning
aws s3api put-bucket-versioning \
  --bucket tf-state-$(date +%s) \
  --versioning-configuration Status=Enabled

# Create DynamoDB table for locks
aws dynamodb create-table \
  --table-name terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5

# Enable encryption
aws dynamodb update-table \
  --table-name terraform-locks \
  --sse-specification Enabled=true,SSEType=KMS
EOF

chmod +x setup-locks.sh
./setup-locks.sh
```

### Configure Backend
```bash
cat > backend.tf << 'EOF'
terraform {
  backend "s3" {
    bucket         = "tf-state-xxxxx"
    key            = "dev/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
EOF

terraform init
```

### Simulate Lock Timeout
```bash
# Terminal 1: Start long operation
terraform apply

# Terminal 2: Try another operation (will wait for lock)
terraform plan
# Output: Acquiring the state lock...

# If lock is stuck, force unlock
LOCK_ID=$(aws dynamodb scan --table-name terraform-locks \
  | jq -r '.Items[0].LockID.S')

terraform force-unlock ${LOCK_ID}

# Verify lock released
aws dynamodb scan --table-name terraform-locks
# Should show empty Items list
```

### Cleanup
```bash
terraform destroy
rm backend.tf
rm -rf .terraform
```

---

## Solution 6: Log Analysis for Complex Errors

### Create Multi-Resource Configuration
```bash
cat > main.tf << 'EOF'
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  
  tags = {
    Name = "main-vpc"
  }
}

resource "aws_subnet" "main" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "us-east-1a"
}

resource "aws_security_group" "main" {
  name   = "main-sg"
  vpc_id = aws_vpc.main.id
  
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Intentional error: security group rule
resource "aws_security_group_rule" "invalid" {
  type              = "ingress"
  from_port         = "invalid"  # ERROR: should be number
  to_port           = 443
  protocol          = "tcp"
  cidr_blocks       = ["0.0.0.0/0"]
  security_group_id = aws_security_group.main.id
}
EOF

# Enable trace logging
export TF_LOG=TRACE
export TF_LOG_PATH=terraform-trace.log

# Run plan
terraform plan 2>&1 | head -50
```

### Analyze Logs
```bash
# Find error origin
grep -n "error\|Error\|invalid" terraform-trace.log | head -20

# Get context around error
grep -B 10 -A 5 "invalid" terraform-trace.log | tail -30

# Follow resource evaluation
grep "aws_security_group_rule" terraform-trace.log | head -20

# Track evaluation order
grep "Evaluating\|Applying\|Creating" terraform-trace.log
```

### Parse Log Output
```bash
# Extract key information
cat > analyze-logs.sh << 'EOF'
#!/bin/bash

LOG_FILE="terraform-trace.log"

echo "=== Error Summary ==="
grep -i "error" ${LOG_FILE} | head -5

echo ""
echo "=== Affected Resources ==="
grep "Error: Invalid" ${LOG_FILE} | grep -oP '(?<=")[^"]*(?=")' | sort -u

echo ""
echo "=== Evaluation Timeline ==="
grep "timestamp\|Evaluating" ${LOG_FILE} | head -10

echo ""
echo "=== Dependency Chain ==="
grep "depends_on\|provider" ${LOG_FILE} | grep -v "^#" | head -10
EOF

chmod +x analyze-logs.sh
./analyze-logs.sh
```

### Fix Configuration
```bash
# Fix type error
cat > main.tf << 'EOF'
# ... same config ...
resource "aws_security_group_rule" "valid" {
  type              = "ingress"
  from_port         = 443  # FIXED: numeric value
  to_port           = 443
  protocol          = "tcp"
  cidr_blocks       = ["0.0.0.0/0"]
  security_group_id = aws_security_group.main.id
}
EOF

# Verify fix
terraform plan
```

### Cleanup
```bash
unset TF_LOG
unset TF_LOG_PATH
rm terraform-trace.log analyze-logs.sh
terraform destroy -auto-approve
rm main.tf
```

---

## Solution 7-10: Complete Debugging Reference

### Debug Commands Cheat Sheet
```bash
# Enable debug output
export TF_LOG=DEBUG           # Standard debug
export TF_LOG=TRACE           # Most verbose
export TF_LOG_PATH=debug.log  # Save to file

# Analyze logs
tail -f debug.log
grep -i "error" debug.log
grep -E "error|failed|invalid" debug.log | wc -l

# State inspection
terraform state list          # All resources
terraform state show resource # Specific resource
terraform state rm resource   # Remove resource
terraform state pull > backup.json  # Backup

# Force operations
terraform refresh             # Reload state
terraform import resource id  # Add existing resource
terraform force-unlock id     # Remove stuck lock

# Validate configuration
terraform validate            # Check syntax
terraform format -recursive   # Format code
terraform plan -json         # JSON output for parsing

# Debug provider issues
terraform init -upgrade       # Update providers
terraform providers          # Show provider versions
terraform console            # Interactive evaluation
```

### Common Issues Matrix

| Issue | Symptoms | Debug Steps | Solution |
|-------|----------|------------|----------|
| State corruption | Plan shows errors after manual deletion | `terraform state show`, `terraform refresh` | `terraform state rm` then re-import |
| Lock timeout | Operations hang indefinitely | Check DynamoDB, look for old locks | Force unlock or wait for timeout |
| Type mismatch | "Inappropriate value for attribute" | Review variable types in validation | Change variable type or usage |
| Missing resource | "Error reading... does not exist" | `terraform state list`, `terraform state show` | Import with `terraform import` or remove |
| Auth failure | "InvalidSignatureException" | Check AWS credentials in debug logs | Verify IAM permissions and credentials |

---

## Verification Commands

```bash
# Test all debugging skills
export TF_LOG=DEBUG

# 1. Create test configuration
terraform init && terraform validate

# 2. Run plan
terraform plan 2>&1 | tee plan.log

# 3. Analyze output
grep -i "error\|warning" plan.log | wc -l

# 4. Check state
terraform state list | wc -l

# 5. Apply if valid
terraform apply -auto-approve

# 6. Verify
terraform plan
# Should show: No changes, infrastructure is up-to-date.

# 7. Cleanup
terraform destroy -auto-approve
unset TF_LOG
```

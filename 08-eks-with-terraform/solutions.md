# Module 08: EKS with Terraform - Solutions

## Exercise 1: Create Basic EKS Cluster Variables

**Solution**:
```hcl
# variables.tf
variable "cluster_name" {
  type        = string
  default     = "my-eks"
  description = "Name of the EKS cluster"
}

variable "cluster_version" {
  type        = string
  default     = "1.28"
  description = "Kubernetes version for EKS cluster"
}

variable "region" {
  type        = string
  default     = "us-east-1"
  description = "AWS region for resources"
}
```

**Explanation**: These variables provide flexibility for cluster configuration without modifying code. Default values allow quick provisioning.

---

## Exercise 2: Create VPC with Proper Kubernetes Tags

**Solution**:
```hcl
# vpc.tf
resource "aws_vpc" "eks" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "${var.cluster_name}-vpc"
  }
}

data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_subnet" "public" {
  count             = 2
  vpc_id            = aws_vpc.eks.id
  cidr_block        = "10.0.${count.index + 1}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name                     = "${var.cluster_name}-public-${count.index + 1}"
    "kubernetes.io/role/elb" = "1"
  }
}

resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.eks.id
  cidr_block        = "10.0.${count.index + 10}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name                            = "${var.cluster_name}-private-${count.index + 1}"
    "kubernetes.io/role/internal-elb" = "1"
  }
}
```

**Explanation**: Kubernetes tags on subnets enable automatic discovery and configuration of load balancers and internal networking. The `count` loop creates subnets across multiple availability zones for high availability.

---

## Exercise 3: Create IAM Role for EKS Cluster

**Solution**:
```hcl
# iam.tf
resource "aws_iam_role" "eks_cluster" {
  name = "${var.cluster_name}-cluster-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "eks.amazonaws.com"
        }
      }
    ]
  })

  tags = {
    Name = "${var.cluster_name}-cluster-role"
  }
}

resource "aws_iam_role_policy_attachment" "eks_cluster_policy" {
  role       = aws_iam_role.eks_cluster.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
}

output "eks_cluster_role_arn" {
  value       = aws_iam_role.eks_cluster.arn
  description = "ARN of the EKS cluster IAM role"
}
```

**Explanation**: The trust policy allows the EKS service to assume this role. `AmazonEKSClusterPolicy` grants permissions for cluster management operations like node registration and networking setup.

---

## Exercise 4: Provision EKS Cluster

**Solution**:
```hcl
# eks.tf
resource "aws_eks_cluster" "main" {
  name            = var.cluster_name
  role_arn        = aws_iam_role.eks_cluster.arn
  version         = var.cluster_version

  vpc_config {
    subnet_ids              = concat(aws_subnet.public[*].id, aws_subnet.private[*].id)
    endpoint_private_access = true
    endpoint_public_access  = true
  }

  depends_on = [
    aws_iam_role_policy_attachment.eks_cluster_policy
  ]

  tags = {
    Name = var.cluster_name
  }
}

output "cluster_endpoint" {
  value       = aws_eks_cluster.main.endpoint
  description = "Kubernetes API server endpoint"
}

output "cluster_name" {
  value = aws_eks_cluster.main.name
}
```

**Command to verify**:
```bash
aws eks describe-cluster --name my-eks --query 'cluster.status'
# Expected output: ACTIVE
```

**Explanation**: `subnet_ids` includes both public and private subnets. The `depends_on` ensures the IAM role policy is attached before cluster creation. Both endpoint access types are enabled for flexibility.

---

## Exercise 5: Create IAM Role for Node Group

**Solution**:
```hcl
# node_iam.tf
resource "aws_iam_role" "node" {
  name = "${var.cluster_name}-node-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "ec2.amazonaws.com"
        }
      }
    ]
  })

  tags = {
    Name = "${var.cluster_name}-node-role"
  }
}

resource "aws_iam_role_policy_attachment" "node_policy" {
  role       = aws_iam_role.node.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
}

resource "aws_iam_role_policy_attachment" "cni_policy" {
  role       = aws_iam_role.node.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
}

resource "aws_iam_role_policy_attachment" "registry_policy" {
  role       = aws_iam_role.node.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
}

output "node_role_arn" {
  value = aws_iam_role.node.arn
}
```

**Explanation**: `AmazonEKSWorkerNodePolicy` allows basic node operations, `AmazonEKS_CNI_Policy` enables pod networking, and `AmazonEC2ContainerRegistryReadOnly` permits pulling images from ECR.

---

## Exercise 6: Create Managed Node Group

**Solution**:
```hcl
# node_group.tf
resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "${var.cluster_name}-ng"
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = aws_subnet.private[*].id
  version         = var.cluster_version

  scaling_config {
    desired_size = 2
    min_size     = 1
    max_size     = 4
  }

  instance_types = ["t3.medium"]
  capacity_type  = "ON_DEMAND"

  depends_on = [
    aws_iam_role_policy_attachment.node_policy,
    aws_iam_role_policy_attachment.cni_policy,
    aws_iam_role_policy_attachment.registry_policy
  ]

  tags = {
    Name = "${var.cluster_name}-ng"
  }
}

output "node_group_id" {
  value = aws_eks_node_group.main.id
}
```

**Commands to verify**:
```bash
kubectl get nodes -o wide
# Expected: 2 nodes with Ready status

kubectl get nodes -L kubernetes.io/arch,kubernetes.io/os
# Shows node architecture and OS
```

**Explanation**: Private subnets provide security for worker nodes. Scaling config enables auto-scaling, and `depends_on` ensures IAM setup completes before node creation.

---

## Exercise 7: Create Security Group for EKS

**Solution**:
```hcl
# security_groups.tf
resource "aws_security_group" "eks" {
  name        = "${var.cluster_name}-sg"
  description = "Security group for EKS cluster"
  vpc_id      = aws_vpc.eks.id

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "${var.cluster_name}-sg"
  }
}

resource "aws_security_group" "node" {
  name        = "${var.cluster_name}-node-sg"
  description = "Security group for EKS nodes"
  vpc_id      = aws_vpc.eks.id

  ingress {
    from_port       = 1025
    to_port         = 65535
    protocol        = "tcp"
    security_groups = [aws_security_group.node.id]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "${var.cluster_name}-node-sg"
  }
}
```

**Explanation**: Security groups control node-to-control plane communication. Node-to-node communication uses ephemeral ports (1025-65535). HTTPS (443) allows communication with the API server.

---

## Exercise 8: Install EKS Add-ons

**Solution**:
```hcl
# addons.tf
resource "aws_eks_addon" "vpc_cni" {
  cluster_name             = aws_eks_cluster.main.name
  addon_name               = "vpc-cni"
  addon_version            = data.aws_eks_addon_version.vpc_cni.version
  resolve_conflicts        = "OVERWRITE"
  service_account_role_arn = aws_iam_role.vpc_cni.arn

  depends_on = [aws_eks_node_group.main]
}

resource "aws_eks_addon" "coredns" {
  cluster_name      = aws_eks_cluster.main.name
  addon_name        = "coredns"
  addon_version     = data.aws_eks_addon_version.coredns.version
  resolve_conflicts = "OVERWRITE"

  depends_on = [aws_eks_node_group.main]
}

resource "aws_eks_addon" "kube_proxy" {
  cluster_name      = aws_eks_cluster.main.name
  addon_name        = "kube-proxy"
  addon_version     = data.aws_eks_addon_version.kube_proxy.version
  resolve_conflicts = "OVERWRITE"

  depends_on = [aws_eks_node_group.main]
}

data "aws_eks_addon_version" "vpc_cni" {
  addon_name             = "vpc-cni"
  kubernetes_version     = var.cluster_version
  most_recent            = true
}

data "aws_eks_addon_version" "coredns" {
  addon_name             = "coredns"
  kubernetes_version     = var.cluster_version
  most_recent            = true
}

data "aws_eks_addon_version" "kube_proxy" {
  addon_name             = "kube-proxy"
  kubernetes_version     = var.cluster_version
  most_recent            = true
}

# IAM role for VPC CNI
resource "aws_iam_role" "vpc_cni" {
  name = "${var.cluster_name}-vpc-cni-role"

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
}

resource "aws_iam_role_policy_attachment" "vpc_cni" {
  role       = aws_iam_role.vpc_cni.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
}
```

**Command to verify**:
```bash
kubectl get pods -n kube-system
# Expected: vpc-cni-*, coredns-*, kube-proxy-* pods in Running state
```

**Explanation**: Add-ons are managed cluster extensions. Using data sources for versions ensures compatibility with the cluster Kubernetes version.

---

## Exercise 9: Configure kubectl Access via Terraform

**Solution**:
```hcl
# kubeconfig.tf
resource "null_resource" "configure_kubectl" {
  provisioner "local-exec" {
    command = "aws eks update-kubeconfig --name ${aws_eks_cluster.main.name} --region ${var.region}"
  }

  depends_on = [aws_eks_node_group.main]
}

output "kubeconfig_command" {
  value       = "aws eks update-kubeconfig --name ${aws_eks_cluster.main.name} --region ${var.region}"
  description = "Command to configure kubectl"
}

# Verify access
resource "null_resource" "verify_access" {
  provisioner "local-exec" {
    command = "kubectl get nodes"
  }

  depends_on = [null_resource.configure_kubectl]
}
```

**Commands to verify**:
```bash
kubectl get nodes
# Expected: 2 nodes listed

kubectl cluster-info
# Shows cluster endpoint and services
```

**Explanation**: `local-exec` provisioner runs the kubeconfig update command on your local machine. The second provisioner verifies that kubectl access is properly configured.

---

## Exercise 10: Create Reusable EKS Module

**Solution**:
```hcl
# modules/eks/main.tf
locals {
  common_tags = merge(
    var.tags,
    {
      Cluster = var.cluster_name
    }
  )
}

# VPC and subnets creation (same as Exercise 2)
resource "aws_vpc" "eks" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true
  tags                 = local.common_tags
}

# EKS cluster (same as Exercise 4)
resource "aws_eks_cluster" "main" {
  name      = var.cluster_name
  role_arn  = aws_iam_role.eks_cluster.arn
  version   = var.kubernetes_version

  vpc_config {
    subnet_ids = concat(aws_subnet.public[*].id, aws_subnet.private[*].id)
  }

  depends_on = [aws_iam_role_policy_attachment.eks_cluster_policy]
  tags       = local.common_tags
}

# Node group (same as Exercise 6)
resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "${var.cluster_name}-ng"
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = aws_subnet.private[*].id

  scaling_config {
    desired_size = var.desired_size
    min_size     = var.min_size
    max_size     = var.max_size
  }

  instance_types = var.instance_types
  depends_on     = [aws_iam_role_policy_attachment.node_policy]
  tags           = local.common_tags
}

# modules/eks/variables.tf
variable "cluster_name" {
  type = string
}

variable "kubernetes_version" {
  type    = string
  default = "1.28"
}

variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"
}

variable "desired_size" {
  type    = number
  default = 2
}

variable "min_size" {
  type    = number
  default = 1
}

variable "max_size" {
  type    = number
  default = 4
}

variable "instance_types" {
  type    = list(string)
  default = ["t3.medium"]
}

variable "tags" {
  type    = map(string)
  default = {}
}

# modules/eks/outputs.tf
output "cluster_endpoint" {
  value = aws_eks_cluster.main.endpoint
}

output "cluster_name" {
  value = aws_eks_cluster.main.name
}

# main.tf (root)
module "production_cluster" {
  source = "./modules/eks"

  cluster_name = "prod-eks"
  vpc_cidr     = "10.0.0.0/16"
  desired_size = 3
  max_size     = 6

  tags = {
    Environment = "production"
  }
}

module "development_cluster" {
  source = "./modules/eks"

  cluster_name = "dev-eks"
  vpc_cidr     = "10.1.0.0/16"
  desired_size = 1
  max_size     = 2

  tags = {
    Environment = "development"
  }
}
```

**Commands to deploy**:
```bash
terraform init
terraform plan
terraform apply

# Verify both clusters
kubectl config get-contexts
aws eks list-clusters --region us-east-1
```

**Explanation**: The module encapsulates all EKS infrastructure, allowing multiple independent clusters to be created with different configurations. Common tags help identify resources belonging to each cluster.

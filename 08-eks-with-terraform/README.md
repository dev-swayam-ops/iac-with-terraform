# Module 08: EKS with Terraform

## What You'll Learn
- **EKS Architecture**: Understanding AWS managed Kubernetes service fundamentals
- **Cluster Creation**: Provisioning EKS clusters with Terraform
- **Node Groups**: Managing worker nodes with managed node groups
- **IAM Integration**: Setting up roles and permissions for EKS
- **Networking**: Configuring VPC, subnets, and security groups for EKS
- **Add-ons**: Installing cluster add-ons (VPC CNI, CoreDNS, kube-proxy)
- **RBAC**: Implementing role-based access control in EKS clusters

## Prerequisites
- Completed modules 00-07 (especially networking and security)
- AWS account with appropriate permissions (EC2, EKS, IAM, VPC)
- Terraform v1.5.0 or higher
- AWS CLI configured with credentials
- `kubectl` installed locally

## Key Concepts

### EKS Cluster
- AWS-managed Kubernetes control plane
- Reduces operational burden of managing Kubernetes
- Integrates with AWS services (IAM, VPC, CloudWatch)

### Managed Node Groups
- EC2 instances managed by AWS
- Auto-scaling capabilities built-in
- Simplified updates and lifecycle management

### Add-ons
- VPC CNI: Container networking interface for pod communication
- CoreDNS: DNS service discovery within cluster
- kube-proxy: Network traffic routing

### RBAC (Role-Based Access Control)
- Fine-grained access control within Kubernetes
- Maps AWS IAM users to Kubernetes roles
- Essential for multi-team environments

## Hands-on Lab: Create Your First EKS Cluster

### Step 1: Create VPC for EKS
```hcl
# vpc.tf
resource "aws_vpc" "eks_vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "eks-vpc"
  }
}

resource "aws_subnet" "eks_public" {
  count             = 2
  vpc_id            = aws_vpc.eks_vpc.id
  cidr_block        = "10.0.${count.index + 1}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name                            = "eks-public-${count.index + 1}"
    "kubernetes.io/role/elb"        = "1"
  }
}

resource "aws_subnet" "eks_private" {
  count             = 2
  vpc_id            = aws_vpc.eks_vpc.id
  cidr_block        = "10.0.${count.index + 10}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name                            = "eks-private-${count.index + 1}"
    "kubernetes.io/role/internal-elb" = "1"
  }
}

# Data source to get available AZs
data "aws_availability_zones" "available" {
  state = "available"
}
```

### Step 2: Create EKS Cluster
```hcl
# eks.tf
resource "aws_eks_cluster" "main" {
  name            = "my-eks-cluster"
  role_arn        = aws_iam_role.eks_cluster.arn
  version         = "1.28"

  vpc_config {
    subnet_ids = concat(
      aws_subnet.eks_public[*].id,
      aws_subnet.eks_private[*].id
    )
  }

  depends_on = [
    aws_iam_role_policy_attachment.eks_cluster_policy
  ]
}

# IAM role for EKS cluster
resource "aws_iam_role" "eks_cluster" {
  name = "eks-cluster-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "eks.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_cluster_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
  role       = aws_iam_role.eks_cluster.name
}
```

### Step 3: Create Managed Node Group
```hcl
# node_group.tf
resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "my-node-group"
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = aws_subnet.eks_private[*].id

  scaling_config {
    desired_size = 2
    min_size     = 1
    max_size     = 4
  }

  instance_types = ["t3.medium"]

  depends_on = [
    aws_iam_role_policy_attachment.node_policy,
    aws_iam_role_policy_attachment.cni_policy
  ]
}

# IAM role for node group
resource "aws_iam_role" "node" {
  name = "eks-node-role"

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

resource "aws_iam_role_policy_attachment" "node_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
  role       = aws_iam_role.node.name
}

resource "aws_iam_role_policy_attachment" "cni_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
  role       = aws_iam_role.node.name
}
```

### Step 4: Validate Cluster
```bash
# Get cluster endpoint
aws eks describe-cluster --name my-eks-cluster --query 'cluster.endpoint'

# Update kubeconfig
aws eks update-kubeconfig --name my-eks-cluster --region us-east-1

# Verify cluster access
kubectl get nodes
# Expected output: 2 nodes in Ready state

# Check cluster info
kubectl cluster-info
```

## Validation
```bash
# Cluster is ready when:
kubectl get nodes -o wide
# Shows 2 nodes with "Ready" status and IP addresses assigned

# Verify cluster version
kubectl version --short

# Check system pods
kubectl get pods -n kube-system
# Should see coredns, vpc-cni, kube-proxy pods
```

## Cleanup
```bash
# Destroy all resources
terraform destroy

# Confirm removal of EKS cluster
aws eks describe-cluster --name my-eks-cluster 2>&1 | grep -i "not found"
```

## Common Mistakes
1. **Missing IAM Policies**: Node group won't start without AmazonEKS_CNI_Policy
2. **Incorrect Subnets**: Public and private subnets must have proper Kubernetes tags
3. **Endpoint Access**: By default, clusters are only accessible from within VPC
4. **Version Mismatch**: Control plane and node group versions should align
5. **Security Groups**: Incorrect security group rules can block node-to-control-plane communication

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Nodes not joining cluster | Verify IAM role policies and security group rules |
| kubectl commands timeout | Check VPC endpoint access configuration |
| Pods pending with CNI errors | Verify VPC CNI add-on is installed and healthy |
| Cluster creation fails | Check IAM role trust policy and EKS service permissions |

## Next Steps
- Proceed to Module 09 for deploying Kubernetes workloads
- Explore EKS add-ons (monitoring, logging, security)
- Implement RBAC for multi-team access

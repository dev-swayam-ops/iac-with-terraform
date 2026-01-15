# Module 08: EKS with Terraform - Cheatsheet

## Essential Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `aws eks create-cluster` | Create EKS cluster (AWS CLI) | `aws eks create-cluster --name my-cluster --version 1.28` |
| `aws eks describe-cluster` | Get cluster details | `aws eks describe-cluster --name my-cluster --query 'cluster.status'` |
| `aws eks list-clusters` | List all clusters in region | `aws eks list-clusters --region us-east-1` |
| `aws eks update-kubeconfig` | Configure kubectl access | `aws eks update-kubeconfig --name my-cluster --region us-east-1` |
| `aws eks create-nodegroup` | Create node group (AWS CLI) | `aws eks create-nodegroup --cluster-name my-cluster --nodegroup-name ng-1` |
| `aws eks describe-nodegroup` | Get node group details | `aws eks describe-nodegroup --cluster-name my-cluster --nodegroup-name ng-1` |

## Terraform Resources

| Resource | Purpose |
|----------|---------|
| `aws_eks_cluster` | Managed Kubernetes cluster |
| `aws_eks_node_group` | Managed group of worker nodes |
| `aws_eks_addon` | Cluster add-on (VPC CNI, CoreDNS, kube-proxy) |
| `aws_iam_role` | IAM role for cluster/nodes |
| `aws_iam_role_policy_attachment` | Attach policies to IAM roles |
| `aws_vpc` | Virtual private cloud for cluster |
| `aws_subnet` | Subnets for cluster networking |
| `aws_security_group` | Security group for traffic rules |

## Kubernetes Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `kubectl get nodes` | List all worker nodes | `kubectl get nodes -o wide` |
| `kubectl describe node` | Get node details | `kubectl describe node node-name` |
| `kubectl get pods -n kube-system` | List system pods | Verify add-ons are running |
| `kubectl cluster-info` | Cluster information | Shows API server and services |
| `kubectl version --short` | Kubernetes version | Check control plane & node versions |
| `kubectl get svc` | List services | `kubectl get svc -A` (all namespaces) |

## Key Terraform Blocks for EKS

### EKS Cluster Definition
```hcl
resource "aws_eks_cluster" "main" {
  name            = "my-cluster"
  role_arn        = aws_iam_role.eks_cluster.arn
  version         = "1.28"

  vpc_config {
    subnet_ids              = aws_subnet.*.id
    endpoint_private_access = true
    endpoint_public_access  = true
  }
}
```

### Managed Node Group
```hcl
resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "my-nodegroup"
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = aws_subnet.private[*].id

  scaling_config {
    desired_size = 2
    min_size     = 1
    max_size     = 4
  }

  instance_types = ["t3.medium"]
}
```

### Add-on Installation
```hcl
resource "aws_eks_addon" "vpc_cni" {
  cluster_name      = aws_eks_cluster.main.name
  addon_name        = "vpc-cni"
  addon_version     = "v1.14.1"
  resolve_conflicts = "OVERWRITE"
}
```

## IAM Policies for EKS

| Policy | Purpose |
|--------|---------|
| `AmazonEKSClusterPolicy` | Required for EKS cluster operation |
| `AmazonEKSWorkerNodePolicy` | Required for worker nodes |
| `AmazonEKS_CNI_Policy` | For pod networking (VPC CNI) |
| `AmazonEC2ContainerRegistryReadOnly` | Pull images from ECR |
| `AmazonEC2ContainerRegistryPowerUser` | Build and push to ECR |

## VPC Tagging for EKS

| Tag Key | Tag Value | Purpose |
|---------|-----------|---------|
| `kubernetes.io/role/elb` | `1` | Public subnets for ELB load balancers |
| `kubernetes.io/role/internal-elb` | `1` | Private subnets for internal load balancers |

## Security Group Rules for EKS

| Direction | Protocol | Port | Source | Purpose |
|-----------|----------|------|--------|---------|
| Ingress | TCP | 1025-65535 | Node SG | Node-to-node communication |
| Ingress | TCP | 443 | VPC CIDR | Node to API server |
| Egress | All | All | 0.0.0.0/0 | All outbound allowed |

## Common Variable Patterns

```hcl
variable "cluster_name" {
  type = string
  description = "EKS cluster name"
}

variable "kubernetes_version" {
  type    = string
  default = "1.28"
  description = "Kubernetes version"
}

variable "desired_size" {
  type    = number
  default = 2
  description = "Desired number of nodes"
}

variable "instance_types" {
  type    = list(string)
  default = ["t3.medium"]
  description = "Node instance types"
}

variable "tags" {
  type    = map(string)
  default = {}
  description = "Tags for all resources"
}
```

## Troubleshooting Checks

| Issue | Command | Expected Result |
|-------|---------|-----------------|
| Cluster status | `aws eks describe-cluster --name my-cluster --query 'cluster.status'` | ACTIVE |
| Nodes ready | `kubectl get nodes` | STATUS = Ready |
| Add-ons running | `kubectl get pods -n kube-system` | All pods Running |
| API access | `kubectl cluster-info` | kubernetes service running |
| Node roles | `aws iam get-role --role-name eks-node-role` | Role exists |

## Useful Data Sources

```hcl
# Get latest AMI for EKS
data "aws_ami" "eks_worker" {
  filter {
    name   = "name"
    values = ["amazon-eks-node-${var.kubernetes_version}-*"]
  }
}

# Get available AZs
data "aws_availability_zones" "available" {
  state = "available"
}

# Get latest add-on version
data "aws_eks_addon_version" "vpc_cni" {
  addon_name         = "vpc-cni"
  kubernetes_version = var.kubernetes_version
  most_recent        = true
}
```

## Performance Tips

- Use `t3.medium` or larger for node instances
- Place nodes in private subnets for security
- Enable auto-scaling with appropriate min/max values
- Use on-demand instances for stable workloads
- Spread nodes across multiple AZs for HA
- Monitor cluster with CloudWatch add-ons

## Cost Optimization

- Use Spot instances for non-critical workloads
- Right-size instances based on workload needs
- Enable auto-scaling to match demand
- Use reserved instances for production clusters
- Remove unused clusters promptly
- Monitor NAT gateway costs (egress charges apply)

# Module 08: EKS with Terraform - Exercises

## Easy Exercises

### Exercise 1: Create Basic EKS Cluster Variables
**Objective**: Define variables for EKS cluster configuration

**Instructions**:
1. Create `variables.tf` with variables for:
   - `cluster_name` (default: "my-eks")
   - `cluster_version` (default: "1.28")
   - `region` (default: "us-east-1")

**Success Criteria**:
- Variables file created with proper descriptions
- All variables have default values
- Variables are of correct types (string)

---

### Exercise 2: Create VPC with Proper Kubernetes Tags
**Objective**: Provision VPC and subnets with required Kubernetes tags

**Instructions**:
1. Create VPC with CIDR block `10.0.0.0/16`
2. Create 2 public subnets with tag `kubernetes.io/role/elb = 1`
3. Create 2 private subnets with tag `kubernetes.io/role/internal-elb = 1`

**Success Criteria**:
- VPC created with correct CIDR
- 4 subnets created with correct tags
- DNS hostnames enabled in VPC

---

### Exercise 3: Create IAM Role for EKS Cluster
**Objective**: Set up IAM role with trust policy for EKS service

**Instructions**:
1. Create IAM role with service principal `eks.amazonaws.com`
2. Attach `AmazonEKSClusterPolicy` managed policy
3. Output the role ARN

**Success Criteria**:
- IAM role created with correct trust policy
- Policy attached successfully
- Role ARN available in outputs

---

### Exercise 4: Provision EKS Cluster
**Objective**: Create EKS cluster with VPC configuration

**Instructions**:
1. Create EKS cluster using the role and subnets from previous exercises
2. Set version to `1.28`
3. Enable endpoint access from public internet

**Success Criteria**:
- Cluster created successfully
- Endpoint accessible via `terraform output`
- Cluster status is "ACTIVE"

---

### Exercise 5: Create IAM Role for Node Group
**Objective**: Set up IAM role for worker nodes

**Instructions**:
1. Create IAM role with EC2 service principal
2. Attach `AmazonEKSWorkerNodePolicy`
3. Attach `AmazonEKS_CNI_Policy`
4. Attach `AmazonEC2ContainerRegistryReadOnly`

**Success Criteria**:
- All 3 policies attached to node role
- Trust policy allows EC2 service
- Role ready for node group

---

## Medium Exercises

### Exercise 6: Create Managed Node Group
**Objective**: Provision worker nodes with auto-scaling configuration

**Instructions**:
1. Create node group with:
   - `desired_size = 2`
   - `min_size = 1, max_size = 4`
   - `instance_types = ["t3.medium"]`
2. Attach to private subnets
3. Set capacity type to ON_DEMAND

**Success Criteria**:
- Node group created successfully
- 2 nodes visible in `kubectl get nodes`
- Nodes show "Ready" status
- Auto-scaling group created

---

### Exercise 7: Create Security Group for EKS
**Objective**: Configure security group with proper ingress/egress rules

**Instructions**:
1. Create security group for EKS cluster
2. Allow all outbound traffic
3. Allow inbound traffic on port 443 (HTTPS) from node security group
4. Allow node-to-node communication

**Success Criteria**:
- Security group created with all required rules
- Applied to EKS cluster
- Nodes can communicate with control plane

---

### Exercise 8: Install EKS Add-ons
**Objective**: Enable cluster add-ons via Terraform

**Instructions**:
1. Create add-on resources for:
   - `vpc-cni` (AWS VPC CNI)
   - `coredns` (DNS service discovery)
   - `kube-proxy` (Network routing)
2. Set all to latest version
3. Preserve on delete

**Success Criteria**:
- All 3 add-ons installed
- Verify with `kubectl get pods -n kube-system`
- Pods in Running state

---

### Exercise 9: Configure kubectl Access via Terraform
**Objective**: Set up kubeconfig output for kubectl access

**Instructions**:
1. Create data source to extract cluster certificate authority
2. Create local_file resource to generate kubeconfig
3. Output the kubeconfig file path
4. Verify access with `kubectl get nodes`

**Success Criteria**:
- Kubeconfig file generated automatically
- `kubectl` commands work without manual configuration
- Successfully retrieve node list

---

### Exercise 10: Create Reusable EKS Module
**Objective**: Build modular EKS infrastructure for reuse

**Instructions**:
1. Create module structure:
   - `modules/eks/` with main.tf, variables.tf, outputs.tf
2. Module should handle:
   - VPC and subnets creation
   - EKS cluster creation
   - Node group creation
   - Add-ons installation
3. Use module in root with custom values
4. Deploy 2 clusters with different configurations

**Success Criteria**:
- Module can be called multiple times
- Both clusters deploy independently
- All resources tagged with cluster name
- Outputs available for both clusters

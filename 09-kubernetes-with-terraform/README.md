# Module 09: Kubernetes with Terraform

## What You'll Learn
- **Kubernetes Provider**: Configuring Terraform to manage Kubernetes resources
- **Deployments**: Creating and managing application deployments
- **Services**: Exposing applications via LoadBalancer and ClusterIP services
- **ConfigMaps & Secrets**: Managing configuration and sensitive data
- **Helm Integration**: Deploying Helm charts through Terraform
- **Namespaces**: Organizing resources with Kubernetes namespaces
- **StatefulSets & DaemonSets**: Managing stateful and node-level workloads

## Prerequisites
- Completed Module 08 (EKS with Terraform)
- Running EKS cluster with kubectl access configured
- Terraform v1.5.0 or higher
- Helm 3.0+ installed (for Helm provider)
- `kubectl` installed and configured

## Key Concepts

### Kubernetes Provider
- Terraform provider for Kubernetes API
- Manages cluster resources declaratively
- Supports multiple authentication methods

### Deployments
- Manages replicas of stateless applications
- Enables rolling updates and rollbacks
- Auto-healing and scheduling capabilities

### Services
- Exposes pods to internal cluster and external traffic
- LoadBalancer: AWS ELB integration for external access
- ClusterIP: Internal service discovery

### ConfigMaps & Secrets
- ConfigMaps: Non-sensitive configuration data
- Secrets: Sensitive data (passwords, tokens, keys)
- Both injected as environment variables or volumes

### Helm Provider
- Manages Helm charts as Terraform resources
- Combines application deployment with infrastructure
- Reduces repetition with templating

## Hands-on Lab: Deploy Application to EKS

### Step 1: Configure Kubernetes Provider
```hcl
# versions.tf
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.23"
    }
    helm = {
      source  = "hashicorp/helm"
      version = "~> 2.11"
    }
  }
}

# Get EKS cluster data (from Module 08)
data "aws_eks_cluster" "main" {
  name = "my-eks-cluster"
}

data "aws_eks_cluster_auth" "main" {
  name = "my-eks-cluster"
}

# Configure Kubernetes provider
provider "kubernetes" {
  host                   = data.aws_eks_cluster.main.endpoint
  cluster_ca_certificate = base64decode(data.aws_eks_cluster.main.certificate_authority[0].data)
  token                  = data.aws_eks_cluster_auth.main.token
}

provider "helm" {
  kubernetes {
    host                   = data.aws_eks_cluster.main.endpoint
    cluster_ca_certificate = base64decode(data.aws_eks_cluster.main.certificate_authority[0].data)
    token                  = data.aws_eks_cluster_auth.main.token
  }
}
```

### Step 2: Create Namespace
```hcl
# namespace.tf
resource "kubernetes_namespace" "app" {
  metadata {
    name = "production"
  }
}
```

### Step 3: Create ConfigMap
```hcl
# configmap.tf
resource "kubernetes_config_map" "app_config" {
  metadata {
    name      = "app-config"
    namespace = kubernetes_namespace.app.metadata[0].name
  }

  data = {
    LOG_LEVEL = "INFO"
    ENVIRONMENT = "production"
    DATABASE_HOST = "db.example.com"
  }
}
```

### Step 4: Create Secret
```hcl
# secret.tf
resource "kubernetes_secret" "db_secret" {
  metadata {
    name      = "db-credentials"
    namespace = kubernetes_namespace.app.metadata[0].name
  }

  type = "Opaque"
  data = {
    username = base64encode("dbuser")
    password = base64encode("secretpassword123")
  }
}
```

### Step 5: Create Deployment
```hcl
# deployment.tf
resource "kubernetes_deployment" "app" {
  metadata {
    name      = "web-app"
    namespace = kubernetes_namespace.app.metadata[0].name
    labels = {
      app = "web-app"
    }
  }

  spec {
    replicas = 3

    selector {
      match_labels = {
        app = "web-app"
      }
    }

    template {
      metadata {
        labels = {
          app = "web-app"
        }
      }

      spec {
        container {
          image = "nginx:latest"
          name  = "nginx"
          port {
            container_port = 80
          }

          env_from {
            config_map_ref {
              name = kubernetes_config_map.app_config.metadata[0].name
            }
          }

          env {
            name = "DB_PASSWORD"
            value_from {
              secret_key_ref {
                name = kubernetes_secret.db_secret.metadata[0].name
                key  = "password"
              }
            }
          }

          resources {
            limits = {
              cpu    = "100m"
              memory = "128Mi"
            }
            requests = {
              cpu    = "50m"
              memory = "64Mi"
            }
          }
        }
      }
    }
  }
}
```

### Step 6: Create Service
```hcl
# service.tf
resource "kubernetes_service" "app" {
  metadata {
    name      = "web-app-lb"
    namespace = kubernetes_namespace.app.metadata[0].name
  }

  spec {
    type = "LoadBalancer"

    selector = {
      app = "web-app"
    }

    port {
      port        = 80
      target_port = 80
      protocol    = "TCP"
    }
  }
}

output "load_balancer_endpoint" {
  value = kubernetes_service.app.status[0].load_balancer[0].ingress[0].hostname
  description = "DNS name of the load balancer"
}
```

### Step 7: Deploy and Validate
```bash
# Apply Kubernetes resources
terraform apply

# Verify deployment
kubectl get deployments -n production
kubectl get pods -n production
kubectl get svc -n production

# Check pod logs
kubectl logs -n production deployment/web-app

# Access the application (wait for ELB)
curl http://<load-balancer-endpoint>
```

## Validation
```bash
# Verify all deployments
kubectl get deployments -A

# Check pod health
kubectl get pods -A -o wide

# Verify services
kubectl get svc -A

# Check ConfigMaps
kubectl get configmaps -n production

# Check Secrets
kubectl get secrets -n production
```

## Cleanup
```bash
# Destroy all Kubernetes resources
terraform destroy

# Verify resources removed
kubectl get deployments -A
kubectl get svc -A
```

## Common Mistakes
1. **Missing Provider Auth**: Kubernetes provider not configured with cluster credentials
2. **Image Pull Errors**: Using private registry images without imagePullSecrets
3. **Resource Limits**: Not setting CPU/memory requests and limits
4. **Service Type Mismatch**: Using LoadBalancer in dev environments (cost)
5. **Secret Encoding**: Forgetting to base64 encode secret data

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Pod in CrashLoopBackOff | Check logs with `kubectl logs`, verify image and resources |
| Deployment not scaling | Verify replica count, check pod events |
| Service has no endpoint | Ensure pod selector matches deployment labels |
| LoadBalancer stuck pending | Check AWS security groups and IAM permissions |
| Helm chart install fails | Verify chart repo, check values syntax |

## Next Steps
- Deploy monitoring stack (Prometheus, Grafana)
- Implement network policies for security
- Set up auto-scaling with HPA (Horizontal Pod Autoscaler)

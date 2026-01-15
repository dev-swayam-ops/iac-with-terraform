# Module 09: Kubernetes with Terraform - Cheatsheet

## Essential kubectl Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `kubectl get pods` | List pods in default namespace | `kubectl get pods -n production` |
| `kubectl describe pod` | Get detailed pod information | `kubectl describe pod pod-name -n production` |
| `kubectl logs` | View pod logs | `kubectl logs pod-name -n production -c container-name` |
| `kubectl exec` | Execute command in pod | `kubectl exec -it pod-name -n production -- bash` |
| `kubectl apply -f` | Apply manifest file | `kubectl apply -f deployment.yaml` |
| `kubectl delete` | Delete resource | `kubectl delete deployment web-app -n production` |
| `kubectl rollout` | Manage deployment rollouts | `kubectl rollout status deployment/web-app -n production` |
| `kubectl port-forward` | Local port forwarding | `kubectl port-forward pod-name 8080:80 -n production` |
| `kubectl get events` | View cluster events | `kubectl get events -n production --sort-by='.lastTimestamp'` |
| `kubectl top nodes` | View node resource usage | `kubectl top nodes` |

## Terraform Resources

| Resource | Purpose |
|----------|---------|
| `kubernetes_namespace` | Create Kubernetes namespace |
| `kubernetes_deployment` | Manage application deployments |
| `kubernetes_service` | Expose pods (ClusterIP, LoadBalancer, NodePort) |
| `kubernetes_config_map` | Store non-sensitive configuration |
| `kubernetes_secret` | Store sensitive data (base64 encoded) |
| `kubernetes_stateful_set` | Manage stateful applications |
| `kubernetes_daemon_set` | Deploy pods on all nodes |
| `kubernetes_job` | Run one-time tasks |
| `kubernetes_cron_job` | Schedule periodic tasks |
| `helm_release` | Deploy Helm charts |

## Common Kubernetes Metadata

```hcl
metadata {
  name      = "resource-name"
  namespace = "production"
  labels = {
    app       = "web-app"
    version   = "1.0"
    team      = "platform"
  }
  annotations = {
    description = "Main web application"
  }
}
```

## Pod Specification Pattern

```hcl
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

        resources {
          requests = {
            cpu    = "100m"
            memory = "128Mi"
          }
          limits = {
            cpu    = "500m"
            memory = "512Mi"
          }
        }
      }
    }
  }
}
```

## Health Probes Reference

| Probe Type | Purpose | Use Case |
|-----------|---------|----------|
| Readiness | Controls traffic to pod | Startup, maintenance |
| Liveness | Triggers pod restart | Deadlock detection |
| Startup | Delays other probes | Slow-starting apps |

```hcl
readiness_probe {
  http_get {
    path = "/health"
    port = 8080
  }
  initial_delay_seconds = 5
  period_seconds        = 10
  timeout_seconds       = 2
  success_threshold     = 1
  failure_threshold     = 3
}
```

## Service Types Comparison

| Type | Cluster Access | External Access | Cost |
|------|---|---|---|
| ClusterIP | ✓ Internal only | ✗ | Free |
| NodePort | ✓ | ✓ Port on nodes | Free |
| LoadBalancer | ✓ | ✓ AWS ELB | $$ |

## ConfigMap Examples

```hcl
# Simple key-value
data = {
  LOG_LEVEL = "INFO"
  ENVIRONMENT = "production"
}

# Multi-line configuration
data = {
  "nginx.conf" = "server { listen 80; }"
}

# Mount as volume
volume_mount {
  name       = "config"
  mount_path = "/etc/config"
  read_only  = true
}
```

## Secret Examples

```hcl
# Opaque secret (base64)
type = "Opaque"
data = {
  username = base64encode("user")
  password = base64encode("pass")
}

# Docker registry secret
type = "kubernetes.io/dockercfg"
data = {
  ".dockercfg" = jsonencode({...})
}
```

## Environment Variable Injection

```hcl
# From ConfigMap (entire map)
env_from {
  config_map_ref {
    name = kubernetes_config_map.app.metadata[0].name
  }
}

# From ConfigMap (specific key)
env {
  name = "LOG_LEVEL"
  value_from {
    config_map_key_ref {
      name = kubernetes_config_map.app.metadata[0].name
      key  = "LOG_LEVEL"
    }
  }
}

# From Secret (specific key)
env {
  name = "DB_PASSWORD"
  value_from {
    secret_key_ref {
      name = kubernetes_secret.db.metadata[0].name
      key  = "password"
    }
  }
}
```

## Volume Types

| Type | Purpose | Lifecycle |
|------|---------|-----------|
| `empty_dir` | Temporary shared storage | Pod lifetime |
| `host_path` | Access node filesystem | Node lifetime |
| `config_map` | Mount ConfigMap as file | Pod lifetime |
| `secret` | Mount Secret as file | Pod lifetime |
| `persistent_volume_claim` | Persistent storage | Until deleted |

## Resource Limits & Requests

```hcl
resources {
  # Minimum guaranteed resources
  requests = {
    cpu    = "100m"      # 0.1 CPU cores
    memory = "128Mi"     # 128 Megabytes
  }

  # Maximum allowed resources
  limits = {
    cpu    = "500m"      # 0.5 CPU cores
    memory = "512Mi"     # 512 Megabytes
  }
}
```

## Useful Data Sources

```hcl
# Get EKS cluster
data "aws_eks_cluster" "main" {
  name = "my-cluster"
}

# Get cluster auth token
data "aws_eks_cluster_auth" "main" {
  name = "my-cluster"
}

# Get Kubernetes version
data "kubernetes_service" "kubernetes" {
  metadata {
    name      = "kubernetes"
    namespace = "default"
  }
}
```

## Helm Integration

```hcl
provider "helm" {
  kubernetes {
    host                   = data.aws_eks_cluster.main.endpoint
    cluster_ca_certificate = base64decode(data.aws_eks_cluster.main.certificate_authority[0].data)
    token                  = data.aws_eks_cluster_auth.main.token
  }
}

resource "helm_release" "nginx" {
  name       = "nginx-ingress"
  repository = "https://kubernetes.github.io/ingress-nginx"
  chart      = "ingress-nginx"
  namespace  = kubernetes_namespace.ingress.metadata[0].name

  values = [
    yamlencode({
      controller = {
        serviceType = "LoadBalancer"
      }
    })
  ]
}
```

## Debugging Commands

| Command | Purpose |
|---------|---------|
| `kubectl describe pod POD_NAME -n NS` | Troubleshoot pod issues |
| `kubectl get events -n NS` | View recent events |
| `kubectl logs POD_NAME -n NS --previous` | Check previous pod logs |
| `kubectl exec -it POD_NAME -n NS -- sh` | Interactive shell in pod |
| `kubectl top pod -n NS` | View pod resource usage |
| `kubectl get all -n NS` | List all resources in namespace |

## Common Issues & Fixes

| Issue | Command | Fix |
|-------|---------|-----|
| Pod CrashLoopBackOff | `kubectl logs POD` | Check application logs for errors |
| No endpoint IP | `kubectl describe svc SERVICE` | Verify pod selector labels |
| Pending LoadBalancer | `kubectl get svc` | Wait for AWS to provision ELB |
| ImagePullBackOff | `kubectl describe pod POD` | Verify image name and registry access |
| OOMKilled | `kubectl describe pod POD` | Increase memory limits |

## Best Practices

1. **Resource Limits**: Always set requests and limits
2. **Health Probes**: Implement readiness and liveness probes
3. **Namespaces**: Separate environments with namespaces
4. **Labels**: Use labels for querying and organization
5. **ConfigMaps**: Separate config from code
6. **Secrets**: Never hardcode secrets in code
7. **RBAC**: Implement role-based access control
8. **Networking**: Use network policies for security

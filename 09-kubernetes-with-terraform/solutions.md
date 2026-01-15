# Module 09: Kubernetes with Terraform - Solutions

## Exercise 1: Configure Kubernetes Provider

**Solution**:
```hcl
# versions.tf
terraform {
  required_version = ">= 1.5"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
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

# provider.tf
data "aws_eks_cluster" "main" {
  name = "my-eks-cluster"
}

data "aws_eks_cluster_auth" "main" {
  name = "my-eks-cluster"
}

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

**Explanation**: The data sources retrieve cluster information from Module 08. The providers authenticate using EKS credentials, enabling Terraform to manage Kubernetes and Helm resources.

---

## Exercise 2: Create Namespace

**Solution**:
```hcl
# namespace.tf
resource "kubernetes_namespace" "production" {
  metadata {
    name = "production"
    labels = {
      name = "production"
      environment = "prod"
    }
  }
}

output "namespace_name" {
  value = kubernetes_namespace.production.metadata[0].name
}
```

**Commands to verify**:
```bash
kubectl get namespace production
kubectl get namespace -o wide
```

**Explanation**: The namespace provides isolation for production resources. Labels help with organization and querying.

---

## Exercise 3: Create ConfigMap

**Solution**:
```hcl
# configmap.tf
resource "kubernetes_config_map" "app_config" {
  metadata {
    name      = "app-config"
    namespace = kubernetes_namespace.production.metadata[0].name
  }

  data = {
    LOG_LEVEL    = "INFO"
    ENVIRONMENT  = "production"
    APP_VERSION  = "1.0.0"
  }

  depends_on = [kubernetes_namespace.production]
}

output "configmap_name" {
  value = kubernetes_config_map.app_config.metadata[0].name
}
```

**Commands to verify**:
```bash
kubectl get configmap -n production
kubectl describe configmap app-config -n production
kubectl get configmap app-config -n production -o yaml
```

**Explanation**: ConfigMaps store non-sensitive configuration data. The `depends_on` ensures the namespace exists before creating the ConfigMap.

---

## Exercise 4: Create Secret

**Solution**:
```hcl
# secret.tf
resource "kubernetes_secret" "app_secrets" {
  metadata {
    name      = "app-secrets"
    namespace = kubernetes_namespace.production.metadata[0].name
  }

  type = "Opaque"

  data = {
    username = base64encode("appuser")
    password = base64encode("SecurePass123!")
  }

  depends_on = [kubernetes_namespace.production]
}

output "secret_name" {
  value = kubernetes_secret.app_secrets.metadata[0].name
}
```

**Commands to verify**:
```bash
kubectl get secrets -n production
kubectl describe secret app-secrets -n production
kubectl get secret app-secrets -n production -o yaml
```

**Explanation**: Secrets store sensitive data with base64 encoding. In production, consider using sealed-secrets or external secret management.

---

## Exercise 5: Create Simple Deployment

**Solution**:
```hcl
# deployment.tf
resource "kubernetes_deployment" "web_app" {
  metadata {
    name      = "web-app"
    namespace = kubernetes_namespace.production.metadata[0].name
    labels = {
      app = "web-app"
    }
  }

  spec {
    replicas = 2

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
              cpu    = "50m"
              memory = "64Mi"
            }
            limits = {
              cpu    = "100m"
              memory = "128Mi"
            }
          }
        }
      }
    }
  }

  depends_on = [kubernetes_namespace.production]
}

output "deployment_name" {
  value = kubernetes_deployment.web_app.metadata[0].name
}
```

**Commands to verify**:
```bash
kubectl get deployments -n production
kubectl get pods -n production
kubectl describe deployment web-app -n production
```

**Explanation**: The deployment manages 2 pod replicas with resource constraints. The selector connects the deployment to pods with matching labels.

---

## Exercise 6: Deployment with ConfigMap & Secret Integration

**Solution**:
```hcl
# deployment_with_env.tf
resource "kubernetes_deployment" "web_app_env" {
  metadata {
    name      = "web-app-env"
    namespace = kubernetes_namespace.production.metadata[0].name
    labels = {
      app = "web-app-env"
    }
  }

  spec {
    replicas = 2

    selector {
      match_labels = {
        app = "web-app-env"
      }
    }

    template {
      metadata {
        labels = {
          app = "web-app-env"
        }
      }

      spec {
        container {
          image = "nginx:latest"
          name  = "nginx"

          port {
            container_port = 80
          }

          # Mount all ConfigMap data as env variables
          env_from {
            config_map_ref {
              name = kubernetes_config_map.app_config.metadata[0].name
            }
          }

          # Mount specific Secret values
          env {
            name = "DB_USER"
            value_from {
              secret_key_ref {
                name = kubernetes_secret.app_secrets.metadata[0].name
                key  = "username"
              }
            }
          }

          env {
            name = "DB_PASSWORD"
            value_from {
              secret_key_ref {
                name = kubernetes_secret.app_secrets.metadata[0].name
                key  = "password"
              }
            }
          }

          resources {
            requests = {
              cpu    = "50m"
              memory = "64Mi"
            }
            limits = {
              cpu    = "100m"
              memory = "128Mi"
            }
          }
        }
      }
    }
  }

  depends_on = [
    kubernetes_namespace.production,
    kubernetes_config_map.app_config,
    kubernetes_secret.app_secrets
  ]
}
```

**Commands to verify**:
```bash
kubectl get deployments -n production
kubectl exec -it deployment/web-app-env -n production -- env | grep -E "LOG_LEVEL|DB_USER|DB_PASSWORD"
kubectl logs -n production deployment/web-app-env
```

**Explanation**: `env_from` loads all ConfigMap keys as variables. Individual `env` blocks map specific Secret values to variable names.

---

## Exercise 7: Create ClusterIP Service

**Solution**:
```hcl
# service_internal.tf
resource "kubernetes_service" "web_app_internal" {
  metadata {
    name      = "web-app-internal"
    namespace = kubernetes_namespace.production.metadata[0].name
    labels = {
      app = "web-app"
    }
  }

  spec {
    type = "ClusterIP"

    selector = {
      app = "web-app"
    }

    port {
      port        = 80
      target_port = 80
      protocol    = "TCP"
    }
  }

  depends_on = [kubernetes_deployment.web_app]
}

output "cluster_ip" {
  value       = kubernetes_service.web_app_internal.spec[0].cluster_ip
  description = "Internal cluster IP for service"
}
```

**Commands to verify**:
```bash
kubectl get svc -n production
kubectl describe svc web-app-internal -n production
kubectl get endpoints -n production
```

**Explanation**: ClusterIP services are accessible only within the cluster. The service routes traffic to pods with matching selector.

---

## Exercise 8: Create LoadBalancer Service

**Solution**:
```hcl
# service_loadbalancer.tf
resource "kubernetes_service" "web_app_lb" {
  metadata {
    name      = "web-app-lb"
    namespace = kubernetes_namespace.production.metadata[0].name
    labels = {
      app = "web-app"
    }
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

  depends_on = [kubernetes_deployment.web_app]
}

output "load_balancer_endpoint" {
  value       = try(kubernetes_service.web_app_lb.status[0].load_balancer[0].ingress[0].hostname, "pending")
  description = "Load balancer endpoint (AWS ELB)"
}
```

**Commands to verify**:
```bash
kubectl get svc -n production web-app-lb
kubectl get svc -n production web-app-lb --watch  # Wait for EXTERNAL-IP
curl http://<external-ip>  # Test access
```

**Explanation**: LoadBalancer type creates an AWS ELB automatically. It may take a few minutes for the endpoint to be assigned.

---

## Exercise 9: Deployment with Health Probes

**Solution**:
```hcl
# deployment_with_probes.tf
resource "kubernetes_deployment" "web_app_healthy" {
  metadata {
    name      = "web-app-healthy"
    namespace = kubernetes_namespace.production.metadata[0].name
    labels = {
      app = "web-app-healthy"
    }
  }

  spec {
    replicas = 2

    selector {
      match_labels = {
        app = "web-app-healthy"
      }
    }

    template {
      metadata {
        labels = {
          app = "web-app-healthy"
        }
      }

      spec {
        container {
          image = "nginx:latest"
          name  = "nginx"

          port {
            container_port = 80
          }

          readiness_probe {
            http_get {
              path = "/"
              port = 80
            }
            initial_delay_seconds = 5
            period_seconds        = 10
            timeout_seconds       = 2
            success_threshold     = 1
            failure_threshold     = 3
          }

          liveness_probe {
            http_get {
              path = "/"
              port = 80
            }
            initial_delay_seconds = 15
            period_seconds        = 20
            timeout_seconds       = 2
            failure_threshold     = 3
          }

          resources {
            requests = {
              cpu    = "50m"
              memory = "64Mi"
            }
            limits = {
              cpu    = "100m"
              memory = "128Mi"
            }
          }
        }
      }
    }
  }

  depends_on = [kubernetes_namespace.production]
}
```

**Commands to verify**:
```bash
kubectl get pods -n production
kubectl describe pod -n production deployment/web-app-healthy
kubectl get events -n production --sort-by='.lastTimestamp'
```

**Explanation**: Readiness probes control traffic; liveness probes trigger restarts. Both use httpGet to check pod health.

---

## Exercise 10: Multi-Container Pod with Sidecar

**Solution**:
```hcl
# deployment_sidecar.tf
resource "kubernetes_deployment" "web_app_sidecar" {
  metadata {
    name      = "web-app-sidecar"
    namespace = kubernetes_namespace.production.metadata[0].name
    labels = {
      app = "web-app-sidecar"
    }
  }

  spec {
    replicas = 1

    selector {
      match_labels = {
        app = "web-app-sidecar"
      }
    }

    template {
      metadata {
        labels = {
          app = "web-app-sidecar"
        }
      }

      spec {
        # Shared volume for logging
        volume {
          name = "logs"
          empty_dir {}
        }

        # Main container
        container {
          image = "nginx:latest"
          name  = "nginx"

          port {
            container_port = 80
          }

          volume_mount {
            name       = "logs"
            mount_path = "/data"
          }

          resources {
            requests = {
              cpu    = "50m"
              memory = "64Mi"
            }
            limits = {
              cpu    = "100m"
              memory = "128Mi"
            }
          }
        }

        # Sidecar container for logging
        container {
          image = "busybox:latest"
          name  = "logger"

          args = ["sh", "-c", "while true; do echo 'logging...'; sleep 10; done"]

          volume_mount {
            name       = "logs"
            mount_path = "/data"
          }

          resources {
            requests = {
              cpu    = "10m"
              memory = "32Mi"
            }
            limits = {
              cpu    = "50m"
              memory = "64Mi"
            }
          }
        }
      }
    }
  }

  depends_on = [kubernetes_namespace.production]
}
```

**Commands to verify**:
```bash
kubectl get pods -n production
kubectl describe pod -n production -l app=web-app-sidecar
kubectl logs -n production -l app=web-app-sidecar -c nginx
kubectl logs -n production -l app=web-app-sidecar -c logger
```

**Explanation**: The sidecar pattern adds functionality (logging) to the main container. The shared volume enables inter-container communication.

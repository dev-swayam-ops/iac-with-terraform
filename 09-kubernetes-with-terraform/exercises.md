# Module 09: Kubernetes with Terraform - Exercises

## Easy Exercises

### Exercise 1: Configure Kubernetes Provider
**Objective**: Set up Terraform to connect to your EKS cluster

**Instructions**:
1. Create `versions.tf` with Kubernetes provider ~> 2.23
2. Add Helm provider ~> 2.11
3. Configure provider using EKS cluster data source (from module 08)
4. Extract cluster endpoint, CA certificate, and auth token

**Success Criteria**:
- Providers configured correctly
- `terraform init` runs without errors
- Can connect to cluster with `terraform plan`

---

### Exercise 2: Create Namespace
**Objective**: Create a Kubernetes namespace for application deployment

**Instructions**:
1. Create a namespace resource named "production"
2. Add metadata with name label
3. Apply the configuration

**Success Criteria**:
- Namespace created successfully
- Verify with `kubectl get namespace production`
- Ready to deploy applications into this namespace

---

### Exercise 3: Create ConfigMap
**Objective**: Create ConfigMap with application configuration

**Instructions**:
1. Create ConfigMap named "app-config"
2. Add key-value pairs:
   - LOG_LEVEL: INFO
   - ENVIRONMENT: production
   - APP_VERSION: 1.0.0
3. Deploy to production namespace

**Success Criteria**:
- ConfigMap created successfully
- Verify with `kubectl get configmap -n production`
- Readable data with `kubectl describe configmap -n production app-config`

---

### Exercise 4: Create Secret
**Objective**: Create Kubernetes Secret for sensitive data

**Instructions**:
1. Create Secret named "app-secrets"
2. Add base64-encoded values:
   - username: base64encode("appuser")
   - password: base64encode("SecurePass123!")
3. Deploy to production namespace

**Success Criteria**:
- Secret created successfully
- Verify with `kubectl get secrets -n production`
- Data is stored securely

---

### Exercise 5: Create Simple Deployment
**Objective**: Deploy a basic application using Nginx

**Instructions**:
1. Create Deployment named "web-app"
2. Deploy 2 replicas of nginx:latest
3. Expose port 80
4. Add resource requests (50m CPU, 64Mi memory)
5. Deploy to production namespace

**Success Criteria**:
- Deployment created successfully
- 2 pods running with `kubectl get pods -n production`
- Pods in Ready state
- All containers started

---

## Medium Exercises

### Exercise 6: Deployment with ConfigMap & Secret Integration
**Objective**: Mount ConfigMap and Secret data into deployment pods

**Instructions**:
1. Create deployment using Exercise 5 as base
2. Mount entire ConfigMap as environment variables
3. Mount specific Secret values:
   - DB_USER from secret username
   - DB_PASSWORD from secret password
4. Use env_from for ConfigMap, env for Secret key-refs

**Success Criteria**:
- Deployment created with env variables
- Verify with `kubectl exec -it pod-name -n production env`
- All environment variables set correctly
- No errors in pod startup logs

---

### Exercise 7: Create ClusterIP Service
**Objective**: Expose deployment internally within cluster

**Instructions**:
1. Create Service named "web-app-internal"
2. Type: ClusterIP
3. Port 80 mapped to container port 80
4. Selector matching web-app deployment
5. Deploy to production namespace

**Success Criteria**:
- Service created with ClusterIP type
- Service has stable cluster IP
- `kubectl get svc -n production` shows the service
- Pods are endpoints in the service

---

### Exercise 8: Create LoadBalancer Service
**Objective**: Expose deployment externally via AWS ELB

**Instructions**:
1. Create Service named "web-app-lb"
2. Type: LoadBalancer
3. Port 80 external to port 80 container
4. Selector matching web-app deployment
5. Configure for production namespace

**Success Criteria**:
- Service created with LoadBalancer type
- AWS ELB created automatically
- External IP/hostname assigned
- Application accessible via load balancer endpoint

---

### Exercise 9: Create Deployment with Liveness & Readiness Probes
**Objective**: Implement health checks for application resilience

**Instructions**:
1. Create deployment with httpGet probes
2. Readiness probe: httpGet on path /health port 80
   - initialDelaySeconds: 5
   - periodSeconds: 10
3. Liveness probe: httpGet on path /health port 80
   - initialDelaySeconds: 15
   - periodSeconds: 20
4. Ensure pods respect health check results

**Success Criteria**:
- Deployment with probes created
- Healthy pods show Ready = 1/1
- Pod restarts tracked with `kubectl get pods`
- Logs show health check activity

---

### Exercise 10: Deploy Multi-Container Pod with Sidecar
**Objective**: Create pod with main container and logging sidecar

**Instructions**:
1. Create deployment with 2 containers:
   - Main: nginx:latest
   - Sidecar: busybox (tail logs from shared volume)
2. Create shared emptyDir volume
3. Mount volume to both containers
4. Configure sidecar to run: `sh -c "tail -f /data/access.log"`

**Success Criteria**:
- Deployment with multiple containers created
- Both containers running in each pod
- Shared volume mounted correctly
- Can see logs from both containers with `kubectl logs`

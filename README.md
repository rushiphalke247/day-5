# TASK 5: Build a Kubernetes Cluster Locally with Minikube

##  Objective
Deploy and manage applications in Kubernetes using Minikube as a local development environment.

## Tools Used
- **Minikube**: Local Kubernetes cluster
- **kubectl**: Kubernetes command-line tool
- **Docker**: Container runtime for Minikube
- **YAML**: Kubernetes manifest files

## Prerequisites
- Docker installed and running

## Setup Instructions

### Step 1: Install Required Tools

#### Install kubectl (if not already installed)
kubectl version --client

# If not installed, use Chocolatey[in Windows]
choco install kubernetes-cli


#### Install Minikube
choco install minikube -y

# Add to PATH (for current session)
$env:PATH += ";C:\ProgramData\chocolatey\lib\minikube\tools"

# Verify installation
minikube version

### Step 2: Start Minikube Cluster
minikube start --driver=docker

# Verify cluster is running
kubectl cluster-info
kubectl get nodes

**Expected Output:**
  minikube v1.35.0 on Microsoft Windows 11
  Using the docker driver based on existing profile
  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default

NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   35s   v1.32.0

## File Structure
day5/
├── kubernetes/
│   ├── deployment.yaml          # Complex deployment with ConfigMap
│   ├── deployment-simple.yaml   # Simple nginx deployment
│   ├── service.yaml             # Service manifests
│   └── service-simple.yaml      # Simple service manifest
└── README.md                    # This documentation
```

## 📝 Kubernetes Manifests

### Deployment Configuration

#### Simple Deployment (deployment-simple.yaml)

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
  labels:
    app: nginx-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "50m"
          limits:
            memory: "128Mi"
            cpu: "100m"

#### Service Configuration (service-simple.yaml)
apiVersion: v1
kind: Service
metadata:
  name: nginx-demo-service
spec:
  selector:
    app: nginx-demo
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-demo-nodeport
spec:
  selector:
    app: nginx-demo
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30090
  type: NodePort

## Deployment Commands

### Deploy the Application
cd day-5

# Apply the deployment
kubectl apply -f deployment-simple.yaml

# Apply the service
kubectl apply -f service-simple.yaml

### Verify Deployment
kubectl get pods

# Check services
kubectl get services

# Get detailed pod information
kubectl describe pods

# Check deployment status
kubectl get deployments


## Verification Commands and Outputs

### 1. Get Pods
kubectl get pods

**Output:**
NAME                          READY   STATUS    RESTARTS   AGE
nginx-demo-7c6c4bf7f8-2x9vl   1/1     Running   0          2m
nginx-demo-7c6c4bf7f8-h8k2n   1/1     Running   0          2m
nginx-demo-7c6c4bf7f8-m9p4l   1/1     Running   0          2m
```

### 2. Get Services
kubectl get services

**Output:**
NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes           ClusterIP   10.96.0.1       <none>        443/TCP        15m
nginx-demo-service   ClusterIP   10.108.85.123   <none>        80/TCP         5m
nginx-demo-nodeport  NodePort    10.96.137.18    <none>        80:30090/TCP   5m


### 3. Describe Pod Details
kubectl describe pod <pod-name>

### 4. Get Pod Logs
kubectl logs <pod-name>

## Scaling Operations

### Scale Up Deployment
kubectl scale deployment nginx-demo --replicas=5

# Verify scaling
kubectl get pods

### Scale Down Deployment
kubectl scale deployment nginx-demo --replicas=2

# Verify scaling
kubectl get pods

**Scaling Output Example:**
# Before scaling
NAME                          READY   STATUS    RESTARTS   AGE
nginx-demo-7c6c4bf7f8-2x9vl   1/1     Running   0          5m
nginx-demo-7c6c4bf7f8-h8k2n   1/1     Running   0          5m
nginx-demo-7c6c4bf7f8-m9p4l   1/1     Running   0          5m

# After scaling to 5
NAME                          READY   STATUS    RESTARTS   AGE
nginx-demo-7c6c4bf7f8-2x9vl   1/1     Running   0          6m
nginx-demo-7c6c4bf7f8-h8k2n   1/1     Running   0          6m
nginx-demo-7c6c4bf7f8-m9p4l   1/1     Running   0          6m
nginx-demo-7c6c4bf7f8-x7k8j   1/1     Running   0          30s
nginx-demo-7c6c4bf7f8-z9m2p   1/1     Running   0          30s

##  Accessing the Application

### Method 1: Port Forward
kubectl port-forward service/nginx-demo-service 8080:80
# Access: http://localhost:8080

### Method 2: NodePort Service
minikube ip

# Access via NodePort
# http://<minikube-ip>:30090

### Method 3: Minikube Service
minikube service nginx-demo-nodeport

## Useful kubectl Commands

### Pod Management
kubectl get pods
kubectl get pods -o wide
kubectl get pods -w
kubectl get pod <pod-name> -o yaml
kubectl delete pod <pod-name>

### Service Management
kubectl get services
kubectl describe service <service-name>
kubectl get endpoints

### Deployment Management
kubectl get deployments
kubectl describe deployment <deployment-name>
kubectl set image deployment/nginx-demo nginx=nginx:1.21
kubectl rollout status deployment/nginx-demo
kubectl rollout undo deployment/nginx-demo

### Logs and Debugging
kubectl logs <pod-name>
kubectl logs -f <pod-name>
kubectl logs -l app=nginx-demo
kubectl exec -it <pod-name> -- /bin/sh

## Service Types Explained

### 1. ClusterIP (Default)
- Internal access only within the cluster
- Best for internal microservices communication

### 2. NodePort
- Exposes service on a static port on each node
- Accessible from outside the cluster via `<NodeIP>:<NodePort>`
- Port range: 30000-32767

### 3. LoadBalancer
- Creates external load balancer (cloud provider dependent)
- In Minikube, use `minikube tunnel` to simulate

### 4. ExternalName
- Maps service to external DNS name
- No proxying involved

## 🧪 Testing and Validation

### Health Checks
kubectl get componentstatuses
kubectl get nodes
kubectl get pods -n kube-system

### Resource Usage
kubectl top nodes
kubectl top pods
minikube addons enable metrics-server

## Cleanup Commands
kubectl delete deployment nginx-demo
kubectl delete service nginx-demo-service nginx-demo-nodeport
kubectl delete -f deployment-simple.yaml
kubectl delete -f service-simple.yaml
kubectl delete pods --all

### Stop Minikube
minikube stop
minikube delete

##  Key Concepts Learned

### 1. Kubernetes Architecture
- **Control Plane**: API Server, etcd, Controller Manager, Scheduler
- **Worker Nodes**: kubelet, kube-proxy, Container Runtime
- **Pods**: Smallest deployable units
- **Services**: Network abstraction for pod access

### 2. YAML Manifests
- Declarative configuration management
- Resource definitions and specifications
- Labels and selectors for resource grouping

### 3. Deployment Strategies
- Rolling updates for zero-downtime deployments
- Replica management and scaling
- Health checks and monitoring

### 4. Service Discovery
- DNS-based service discovery
- Service types and access patterns
- Load balancing across pods

## Learning Outcomes

By completing this task, you have learned:

 **Minikube Setup**: How to install and configure a local Kubernetes cluster  
 **YAML Manifests**: Creating and managing Kubernetes resource definitions  
 **Pod Management**: Deploying, scaling, and monitoring application pods  
 **Service Exposure**: Different ways to expose applications within and outside the cluster  
 **kubectl Commands**: Essential commands for Kubernetes cluster management  
 **Scaling Operations**: Horizontal scaling of applications  
 **Debugging**: Troubleshooting common Kubernetes issues  
 **Best Practices**: Resource management and configuration patterns  

## Task Checklist

- [x] Install Minikube & start the cluster
- [x] Create deployment.yaml for an app  
- [x] Expose app using service.yaml
- [x] Use kubectl get pods to verify
- [x] Scale deployments using kubectl scale  
- [x] Use kubectl describe for logs
- [x] Create comprehensive documentation

All deliverables completed successfully:
- ✅ YAML files created and working
- ✅ Application deployed and accessible  
- ✅ Scaling demonstrated
- ✅ Comprehensive documentation provided
- ✅ Understanding of Kubernetes basics achieved

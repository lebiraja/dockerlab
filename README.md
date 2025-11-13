# 🐳 Docker & Kubernetes Lab – Complete Repository

**Docker Hub Repository:** https://hub.docker.com/r/lebiraja/flaskapp  
**Image:** `lebiraja/flaskapp:v1`

---

## 📦 **What's Included**

This repository contains 6 complete Docker & Kubernetes experiments with full source code, YAML configurations, and comprehensive documentation.

### **Experiment Breakdown:**

| Exp | Name | Type | Status |
|---|---|---|---|
| 1 | Flask Docker Application | Container | ✅ Pushed to Docker Hub |
| 2 | Nginx Web App | Container | 📝 Reference |
| 3 | Helm Deployment | Kubernetes | 📝 Reference |
| 4 | Database CRD | Kubernetes | 📝 Reference |
| 5 | CronTask CRD | Kubernetes | 📝 Reference |
| 6 | Control-plane & Data-plane | Kubernetes | 📝 Reference |

---

## 🚀 **Quick Start**

### **Pull and Run Flask App**
```bash
docker pull lebiraja/flaskapp:v1
docker run -p 8000:8000 -d lebiraja/flaskapp:v1
curl http://localhost:8000
```

### **Expected Output**
```
Hello, World from Docker!
```

---

## 📁 **Repository Structure**

```
Docker_Lab_Experiments/
│
├── README.md                        # This file
├── DETAILED_ANALYSIS.md             # Complete lab documentation
├── Docker_Lab_Complete.md           # Original reference docs
│
├── EXP-1/                           # ✅ PUSHED TO DOCKER HUB
│   ├── Dockerfile                   # Python 3.9-slim Flask container
│   ├── app.py                       # Flask "Hello World" application
│   ├── requirements.txt             # Python dependencies
│   └── README.md                    # EXP-1 specific guide
│
├── EXP-2/                           # Nginx Web Server
│   ├── commands.txt                 # Docker commands for Nginx
│   └── README.md                    # EXP-2 specific guide
│
├── EXP-3/                           # Helm Deployment
│   ├── helm_commands.txt            # Helm workflow commands
│   └── README.md                    # EXP-3 specific guide
│
├── EXP-4/                           # Database CRD
│   ├── CRD1.yaml                    # Database CRD definition
│   ├── obj.yaml                     # Database instance
│   └── README.md                    # EXP-4 specific guide
│
├── EXP-5/                           # CronTask CRD
│   ├── myapp.yaml                   # CronTask CRD definition
│   ├── obj1.yaml                    # CronTask instance
│   └── README.md                    # EXP-5 specific guide
│
└── EXP-6/                           # Control-plane & Data-plane
    ├── cp-config.yaml               # Control-plane ConfigMap
    ├── cp-manager.yaml              # Control-plane Pod
    ├── cp-service.yaml              # Control-plane Service
    ├── dp-agent.yaml                # Data-plane Pod
    └── README.md                    # EXP-6 specific guide
```

---

## 🐋 **Docker Hub Image Details**

### **Pushed Image**
- **Repository:** `lebiraja/flaskapp`
- **Tag:** `v1`
- **Full Reference:** `lebiraja/flaskapp:v1`
- **Base Image:** `python:3.9-slim`
- **Size:** ~856 bytes digest

### **Image Contents**
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --upgrade pip && pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```

### **Installed Packages**
- Flask==2.0.1
- numpy==1.20.2
- pandas==1.3.5
- requests==2.25.1
- Werkzeug==2.0.3

---

## 📋 **Detailed Experiment Guides**

### **Experiment 1: Flask Docker Application** ✅

**What you'll learn:**
- Building Docker images
- Dockerfile best practices
- Container lifecycle management
- Docker Hub integration

**Key Commands:**
```bash
# Build image
cd EXP-1
docker build -t lebiraja/flaskapp:v1 .

# Run container
docker run -p 8000:8000 -d lebiraja/flaskapp:v1

# Test application
curl http://localhost:8000

# Push to Docker Hub
docker push lebiraja/flaskapp:v1
```

**Application Access:**
- URL: `http://localhost:8000`
- Response: `Hello, World from Docker!`

---

### **Experiment 2: Nginx Web Server**

**What you'll learn:**
- Using pre-built Docker Hub images
- Port mapping and binding
- Container orchestration basics

**Key Commands:**
```bash
# Pull Nginx image
docker pull nginx:latest

# Run with port binding
docker run -p 9000:80 -d nginx:latest

# Access web server
curl http://localhost:9000
```

---

### **Experiment 3: Helm Deployment**

**What you'll learn:**
- Kubernetes package management
- Helm chart repositories
- Release lifecycle (install, upgrade, rollback)

**Key Commands:**
```bash
# Setup Helm
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Install WordPress
helm install my-wordpress bitnami/wordpress

# Manage releases
helm upgrade my-wordpress bitnami/wordpress
helm rollback my-wordpress 1
helm uninstall my-wordpress
```

**Prerequisites:**
- Kubernetes enabled (Docker Desktop or Minikube)
- Helm installed

---

### **Experiment 4: Database CRD**

**What you'll learn:**
- Custom Resource Definitions (CRDs)
- Kubernetes API extension
- Custom resource instantiation

**Key Files:**
- `CRD1.yaml` - Defines "Database" resource type
- `obj.yaml` - Creates Database instance

**Key Commands:**
```bash
cd EXP-4

# Register CRD
kubectl apply -f CRD1.yaml

# Create instance
kubectl apply -f obj.yaml

# View resources
kubectl get database
kubectl describe database my-db
```

---

### **Experiment 5: CronTask CRD**

**What you'll learn:**
- Scheduled task resources
- Cron expressions in Kubernetes
- CRD schema validation

**Key Files:**
- `myapp.yaml` - Defines "CronTask" resource type
- `obj1.yaml` - Creates CronTask instance (hourly backup)

**Key Commands:**
```bash
cd EXP-5

# Register CRD
kubectl apply -f myapp.yaml

# Create scheduled task
kubectl apply -f obj1.yaml

# View cron tasks
kubectl get crontask
kubectl get ct  # short name
```

**Schedule Reference:**
```
0 * * * *
│ │ │ │ │
│ │ │ │ └── Day of week (0-6)
│ │ │ └──── Month (1-12)
│ │ └────── Day of month (1-31)
│ └──────── Hour (0-23)
└────────── Minute (0-59)
```

---

### **Experiment 6: Control-plane & Data-plane Architecture**

**What you'll learn:**
- Multi-namespace Kubernetes architecture
- Service discovery and DNS
- Cross-namespace communication
- Distributed systems concepts

**Architecture:**
```
Control-Plane (cp namespace)
    │
    ├── cp-manager Pod (httpd)
    ├── cp-policies ConfigMap
    └── cp-api Service
    
    ↓ (DNS: cp-api.cp.svc.cluster.local)
    
Data-Planes
    ├── dp-node1 namespace
    ├── dp-node2 namespace
    └── dp-node3 namespace
```

**Key Commands:**
```bash
cd EXP-6

# Create namespaces
kubectl create namespace cp
kubectl create namespace dp-node1
kubectl create namespace dp-node2
kubectl create namespace dp-node3

# Deploy control-plane
kubectl apply -f cp-config.yaml
kubectl apply -f cp-manager.yaml
kubectl apply -f cp-service.yaml

# Deploy data-planes
kubectl apply -f dp-agent.yaml -n dp-node1
kubectl apply -f dp-agent.yaml -n dp-node2
kubectl apply -f dp-agent.yaml -n dp-node3

# Test communication
kubectl exec -it -n dp-node1 dp-agent -- sh
wget -qO- http://cp-api.cp.svc.cluster.local
```

---

## 🛠️ **Installation & Setup**

### **Prerequisites**

**For Docker Experiments (EXP-1, EXP-2):**
- Docker Desktop or Docker Engine
- Minimum 2GB RAM
- 5GB free disk space

**For Kubernetes Experiments (EXP-3 to EXP-6):**
- Docker Desktop with Kubernetes enabled, OR
- Minikube installed
- kubectl installed
- Helm 3+ installed

### **Install Kubernetes (Docker Desktop)**
1. Open Docker Desktop Settings
2. Go to Kubernetes tab
3. Check "Enable Kubernetes"
4. Wait for cluster to start (~5 minutes)

### **Install Helm**
```powershell
# Windows (Chocolatey)
choco install kubernetes-helm

# macOS (Homebrew)
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### **Verify Installation**
```bash
docker --version
kubectl version --client
helm version
```

---

## 📚 **Documentation Files**

1. **DETAILED_ANALYSIS.md** - Complete technical reference with:
   - Full breakdown of each experiment
   - Code explanations
   - Parameter references
   - Command workflows
   - Architecture diagrams

2. **Docker_Lab_Complete.md** - Original reference documentation

3. **README.md** (this file) - Quick start and overview

---

## 🎯 **Learning Path**

### **Beginner (Container Basics)**
1. Start with **EXP-1** - Build and run Flask app
2. Move to **EXP-2** - Deploy pre-built Nginx image
3. Focus: Docker fundamentals, image building, container execution

### **Intermediate (Kubernetes Basics)**
4. Learn **EXP-3** - Deploy with Helm
5. Understand **EXP-4** - Custom resources (Database)
6. Focus: Kubernetes basics, package management, API extension

### **Advanced (Distributed Systems)**
7. Study **EXP-5** - Scheduled tasks (CronTask)
8. Master **EXP-6** - Multi-namespace architecture
9. Focus: Complex architectures, cross-namespace communication, distributed patterns

---

## 🐳 **Docker Hub Commands**

### **Pull Latest Image**
```bash
docker pull lebiraja/flaskapp:v1
```

### **Run Container**
```bash
docker run -p 8000:8000 -d lebiraja/flaskapp:v1
```

### **View Docker Hub Repository**
```bash
# Search on Docker Hub
docker search lebiraja

# View image info
docker inspect lebiraja/flaskapp:v1
```

---

## 📊 **Quick Reference Commands**

### **Docker Commands**
```bash
# Image management
docker build -t image:tag .
docker tag image:tag repo/image:tag
docker push repo/image:tag
docker pull repo/image:tag

# Container management
docker run -p host:container -d image:tag
docker ps -a
docker exec -it container /bin/sh
docker logs container
docker stop container
docker rm container
```

### **Kubernetes Commands**
```bash
# Namespaces
kubectl create namespace name
kubectl get ns
kubectl delete namespace name

# Resources
kubectl apply -f file.yaml
kubectl get resource-type
kubectl describe resource-type name
kubectl delete resource-type name
kubectl edit resource-type name

# Pods
kubectl exec -it pod -- sh
kubectl logs pod
kubectl logs pod -f
```

### **Helm Commands**
```bash
# Repository
helm repo add name url
helm repo update
helm search repo chart

# Releases
helm install name chart
helm upgrade name chart
helm rollback name revision
helm uninstall name
helm list
```

---

## 🔧 **Troubleshooting**

### **Docker Issues**
```bash
# Docker not starting
# Solution: Restart Docker Desktop or Docker daemon

# Port already in use
# Solution: Use different port: docker run -p 9000:8000 image:tag

# Image not found
# Solution: Pull first: docker pull image:tag
```

### **Kubernetes Issues**
```bash
# kubectl: command not found
# Solution: Install kubectl or add to PATH

# Namespace not found
# Solution: Create namespace first: kubectl create namespace name

# Pod not starting
# Solution: Check logs: kubectl logs pod-name
```

---

## 📝 **File Descriptions**

### **EXP-1 Files**
| File | Purpose |
|---|---|
| Dockerfile | Defines container image |
| app.py | Flask application code |
| requirements.txt | Python package dependencies |

### **EXP-2 Files**
| File | Purpose |
|---|---|
| commands.txt | Docker commands for Nginx |

### **EXP-3 Files**
| File | Purpose |
|---|---|
| helm_commands.txt | Helm deployment commands |

### **EXP-4 Files**
| File | Purpose |
|---|---|
| CRD1.yaml | Database CRD definition |
| obj.yaml | Database resource instance |

### **EXP-5 Files**
| File | Purpose |
|---|---|
| myapp.yaml | CronTask CRD definition |
| obj1.yaml | CronTask resource instance |

### **EXP-6 Files**
| File | Purpose |
|---|---|
| cp-config.yaml | Control-plane ConfigMap |
| cp-manager.yaml | Control-plane Pod |
| cp-service.yaml | Control-plane Service |
| dp-agent.yaml | Data-plane Pod |

---

## 🎓 **Key Concepts Covered**

### **Docker Concepts**
✅ Dockerfile creation and optimization  
✅ Docker image building  
✅ Container lifecycle management  
✅ Port mapping and networking  
✅ Docker Hub registry interaction  

### **Kubernetes Concepts**
✅ Pods and containers  
✅ Services and service discovery  
✅ ConfigMaps and configuration management  
✅ Namespaces and resource isolation  
✅ Custom Resource Definitions (CRDs)  
✅ Multi-namespace architectures  

### **DevOps Concepts**
✅ Container orchestration  
✅ Infrastructure as Code (IaC)  
✅ Package management with Helm  
✅ Version control and rollback  
✅ Release lifecycle management  

---

## 🔗 **Useful Links**

- **Docker Documentation:** https://docs.docker.com
- **Docker Hub:** https://hub.docker.com
- **Kubernetes Documentation:** https://kubernetes.io/docs
- **Helm Documentation:** https://helm.sh/docs
- **lebiraja's Docker Hub:** https://hub.docker.com/u/lebiraja

---

## 📋 **Checklist for Lab Completion**

### **Docker Experiments**
- [ ] EXP-1: Build and run Flask app locally
- [ ] EXP-1: Push image to Docker Hub
- [ ] EXP-2: Pull and run Nginx image
- [ ] EXP-2: Access Nginx on localhost:9000

### **Kubernetes Experiments**
- [ ] Enable Kubernetes on Docker Desktop
- [ ] EXP-3: Install and deploy Helm chart
- [ ] EXP-4: Create and use Database CRD
- [ ] EXP-5: Create and use CronTask CRD
- [ ] EXP-6: Deploy control-plane and data-planes
- [ ] EXP-6: Test cross-namespace communication

---

## 💾 **Docker Hub Push Summary**

✅ **Status:** Successfully pushed to Docker Hub  
✅ **Repository:** lebiraja/flaskapp  
✅ **Image Tag:** v1  
✅ **Size:** 856 bytes  
✅ **Availability:** Public  
✅ **Pull Command:** `docker pull lebiraja/flaskapp:v1`  

---

## 📝 **Version History**

| Version | Date | Changes |
|---|---|---|
| 1.0 | Nov 13, 2025 | Initial release with all 6 experiments |
| | | Flask app pushed to Docker Hub |

---

## ⭐ **Support & Questions**

For questions about specific experiments, refer to:
- `DETAILED_ANALYSIS.md` - Complete technical reference
- `Docker_Lab_Complete.md` - Original documentation
- Individual experiment README files

---

**Happy Learning! 🎉**

*Last Updated: November 13, 2025*  
*Author: Docker Lab Repository*  
*Docker Hub: lebiraja/flaskapp:v1*

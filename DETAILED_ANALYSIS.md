# Docker & Kubernetes Lab – Detailed Analysis & Documentation

**Last Updated:** November 13, 2025  
**Lab Location:** `c:\Users\lebiraja\LAB\Docker_Lab_Experiments`

---

## 📋 **Table of Contents**

1. [Folder Structure Overview](#folder-structure-overview)
2. [Experiment 1 – Flask Docker Application](#experiment-1--flask-docker-application)
3. [Experiment 2 – Nginx Web App](#experiment-2--nginx-web-app)
4. [Experiment 3 – Helm Deployment](#experiment-3--helm-deployment)
5. [Experiment 4 – Database CRD](#experiment-4--database-crd)
6. [Experiment 5 – CronTask CRD](#experiment-5--crontask-crd)
7. [Experiment 6 – Control-plane & Data-plane Architecture](#experiment-6--control-plane--data-plane-architecture)
8. [Quick Reference Guide](#quick-reference-guide)

---

## 📁 **Folder Structure Overview**

```
Docker_Lab_Experiments/
├── Docker_Lab_Complete.md          # Original reference documentation
├── DETAILED_ANALYSIS.md             # This file
├── EXP-1/                           # Flask Docker Application
│   ├── app.py                       # Flask application source code
│   ├── Dockerfile                   # Docker image build configuration
│   └── requirements.txt             # Python dependencies
├── EXP-2/                           # Nginx Web App
│   └── commands.txt                 # Docker commands for Nginx
├── EXP-3/                           # Helm Deployment
│   └── helm_commands.txt            # Helm chart commands
├── EXP-4/                           # Database CRD
│   ├── CRD1.yaml                    # CustomResourceDefinition for Database
│   └── obj.yaml                     # Database instance object
├── EXP-5/                           # CronTask CRD
│   ├── myapp.yaml                   # CustomResourceDefinition for CronTask
│   └── obj1.yaml                    # CronTask instance object
└── EXP-6/                           # Control-plane & Data-plane Architecture
    ├── cp-config.yaml               # Control-plane ConfigMap
    ├── cp-manager.yaml              # Control-plane Manager Pod
    ├── cp-service.yaml              # Control-plane Service
    └── dp-agent.yaml                # Data-plane Agent Pod
```

**Total Files:** 18 files across 6 experiments + 2 documentation files

---

# 🔬 **EXPERIMENT 1 – Flask Docker Application**

## 🎯 **Objective**
Build and containerize a Python Flask application using Docker, demonstrating basic image building, container execution, and port binding.

## 📊 **Experiment Type:** Container Creation & Deployment

### **Files Included**

#### **1. Dockerfile**
**Location:** `EXP-1/Dockerfile`  
**Purpose:** Defines Docker image build instructions  
**Size:** 8 lines

```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --upgrade pip && pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```

**Breakdown:**
| Instruction | Purpose |
|---|---|
| `FROM python:3.9-slim` | Uses official Python 3.9 slim image as base |
| `WORKDIR /app` | Sets working directory inside container |
| `COPY requirements.txt .` | Copies dependencies file |
| `RUN pip install...` | Installs Python packages |
| `COPY . .` | Copies application code |
| `EXPOSE 8000` | Declares port 8000 for Flask app |
| `CMD ["python", "app.py"]` | Runs Flask app on container startup |

**Key Features:**
- ✅ Efficient layering (requirements before source code)
- ✅ Slim base image reduces size
- ✅ Port exposed for external access

---

#### **2. app.py**
**Location:** `EXP-1/app.py`  
**Purpose:** Flask web application  
**Language:** Python  
**Size:** 11 lines

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return 'Hello, World from Docker!'

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0')
```

**Breakdown:**
| Component | Purpose |
|---|---|
| `from flask import Flask` | Imports Flask framework |
| `app = Flask(__name__)` | Creates Flask application instance |
| `@app.route('/')` | Defines root endpoint |
| `home()` function | Returns simple greeting message |
| `app.run(debug=True, host='0.0.0.0')` | Starts server on all interfaces |

**Key Features:**
- ✅ Simple "Hello World" application
- ✅ Debug mode enabled for development
- ✅ Listens on all interfaces (`0.0.0.0`)

---

#### **3. requirements.txt**
**Location:** `EXP-1/requirements.txt`  
**Purpose:** Python package dependencies  
**Lines:** 5

```
Flask==2.0.1
numpy==1.20.2
pandas==1.3.5
requests==2.25.1
Werkzeug==2.0.3
```

**Dependency Details:**
| Package | Version | Purpose |
|---|---|---|
| Flask | 2.0.1 | Web framework |
| numpy | 1.20.2 | Numerical computing |
| pandas | 1.3.5 | Data manipulation |
| requests | 2.25.1 | HTTP client library |
| Werkzeug | 2.0.3 | WSGI utility library (Flask dependency) |

---

### **🛠️ Command Workflow**

#### **1. Build Docker Image**
```bash
cd EXP-1
docker build -t startup/flaskapp:v1 .
```
**Expected Output:** Image successfully built with tag `startup/flaskapp:v1`

#### **2. Run Container**
```bash
docker run -p 8000:8000 -d startup/flaskapp:v1
```
**Parameters:**
- `-p 8000:8000` → Maps port 8000 (host) to port 8000 (container)
- `-d` → Runs in detached mode
- `startup/flaskapp:v1` → Image name and tag

#### **3. Verify Container**
```bash
docker ps
```
**Expected:** Shows running container with port mapping `0.0.0.0:8000->8000/tcp`

#### **4. Test Application**
```bash
curl http://localhost:8000
```
**Expected Response:** `Hello, World from Docker!`

#### **5. Tag for Docker Hub**
```bash
docker tag startup/flaskapp:v1 yourusername/flaskapp:v1
```

#### **6. Push to Docker Hub**
```bash
docker push yourusername/flaskapp:v1
```

#### **7. Stop & Cleanup**
```bash
docker stop <container-id>
docker rm <container-id>
docker rmi startup/flaskapp:v1
```

---

### **📝 Key Learning Points**

✅ **Multi-stage concept** - Dockerfile defines image layers  
✅ **Port exposure** - EXPOSE instruction declares intent, `-p` actually binds  
✅ **Entry point** - CMD defines default command  
✅ **Working directory** - WORKDIR isolates application files  
✅ **Registry interaction** - Tag and push workflows for sharing  

---

# 🔬 **EXPERIMENT 2 – Nginx Web App**

## 🎯 **Objective**
Deploy a production-ready Nginx web server using pre-built Docker images from Docker Hub, demonstrating container orchestration and port binding.

## 📊 **Experiment Type:** Container Deployment from Registry

### **Files Included**

#### **1. commands.txt**
**Location:** `EXP-2/commands.txt`  
**Purpose:** Quick reference for Nginx deployment commands  
**Format:** Plain text commands

```plaintext
docker images
docker pull nginx:latest
docker run nginx:latest
docker run -p 9000:80 -d nginx:latest
docker ps -a
```

---

### **🛠️ Detailed Command Workflow**

#### **Step 1: List Local Images**
```bash
docker images
```
**Purpose:** Shows all pulled images on local system  
**Shows:** Repository, Tag, Image ID, Created date, Size

#### **Step 2: Pull Nginx Image**
```bash
docker pull nginx:latest
```
**Purpose:** Downloads official Nginx image from Docker Hub  
**Expected Output:** Pulls multiple layers, extracts image  
**Size:** Approximately 150MB

#### **Step 3: Run Nginx (Interactive)**
```bash
docker run nginx:latest
```
**Purpose:** Starts container in foreground  
**Limitation:** Blocks terminal, can only stop with Ctrl+C  
**Use Case:** Testing/debugging

#### **Step 4: Run Nginx (Detached with Port Binding)**
```bash
docker run -p 9000:80 -d nginx:latest
```
**Parameters:**
| Parameter | Meaning |
|---|---|
| `-p 9000:80` | Maps host port 9000 → container port 80 |
| `-d` | Detached mode (runs in background) |
| `nginx:latest` | Image name and tag |

**Access Web Server:**
```bash
curl http://localhost:9000
```
**Expected Response:** Nginx welcome HTML page

#### **Step 5: View All Containers**
```bash
docker ps -a
```
**Shows:** All containers (running and stopped)  
**Useful for:** Container management and cleanup

---

### **📝 Key Learning Points**

✅ **Registry interaction** - Pulling pre-built images  
✅ **Port mapping** - Exposing container services  
✅ **Detached execution** - Background running  
✅ **Image reusability** - Using official images  
✅ **Simplicity** - No Dockerfile needed  

---

# 🔬 **EXPERIMENT 3 – Helm Deployment**

## 🎯 **Objective**
Deploy applications to Kubernetes using Helm charts, demonstrating package management, lifecycle operations, and version control in Kubernetes.

## 📊 **Experiment Type:** Kubernetes Package Management

### **Files Included**

#### **1. helm_commands.txt**
**Location:** `EXP-3/helm_commands.txt`  
**Purpose:** Commands for Helm chart lifecycle management  
**Format:** Plain text commands

```plaintext
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo wordpress
helm install my-wordpress bitnami/wordpress
kubectl get all
helm upgrade my-wordpress bitnami/wordpress
minikube service my-wordpress --url
helm rollback my-wordpress 1
helm uninstall my-wordpress
```

---

### **🛠️ Detailed Command Workflow**

#### **Prerequisites**
```bash
# Enable Kubernetes in Docker Desktop
# Verify Kubernetes is running
kubectl get nodes
```

#### **Step 1: Add Bitnami Repository**
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```
**Purpose:** Adds Bitnami Helm chart repository  
**Result:** Registers repository locally

#### **Step 2: Update Repository**
```bash
helm repo update
```
**Purpose:** Fetches latest chart metadata  
**Output:** Updates available versions

#### **Step 3: Search for WordPress Chart**
```bash
helm search repo wordpress
```
**Purpose:** Searches available charts  
**Output:** Shows chart versions and descriptions

**Example Output:**
```
NAME                    CHART VERSION   APP VERSION   DESCRIPTION
bitnami/wordpress       15.0.0          6.1.1         WordPress is a powerful...
```

#### **Step 4: Install WordPress Release**
```bash
helm install my-wordpress bitnami/wordpress
```
**Purpose:** Deploys WordPress to Kubernetes  
**Parameters:**
- `my-wordpress` → Release name (identifier)
- `bitnami/wordpress` → Chart to install

**Output:** Shows installed resources (Deployments, Services, etc.)

#### **Step 5: View All Kubernetes Resources**
```bash
kubectl get all
```
**Purpose:** Lists all created resources  
**Shows:** Pods, Services, Deployments, StatefulSets, etc.

#### **Step 6: Check Services**
```bash
kubectl get svc
```
**Purpose:** Lists all Kubernetes Services  
**Output:** Shows service names, cluster IPs, external IPs, ports

#### **Step 7: Upgrade Release**
```bash
helm upgrade my-wordpress bitnami/wordpress
```
**Purpose:** Updates existing release with new chart version  
**Use Case:** Version updates, configuration changes

#### **Step 8: Get Service URL (Minikube)**
```bash
minikube service my-wordpress --url
```
**Purpose:** Gets URL to access WordPress  
**Output:** Returns accessible URL

#### **Step 9: Rollback Version**
```bash
helm rollback my-wordpress 1
```
**Purpose:** Reverts to previous release revision  
**Parameter:** `1` → Revision number to rollback to

#### **Step 10: Uninstall Release**
```bash
helm uninstall my-wordpress
```
**Purpose:** Removes all resources created by Helm  
**Cleans up:** Pods, Services, ConfigMaps, etc.

---

### **📝 Key Learning Points**

✅ **Package management** - Helm as Kubernetes package manager  
✅ **Repository management** - Adding and updating chart repos  
✅ **Release lifecycle** - Install → Upgrade → Rollback → Uninstall  
✅ **Version control** - Chart versioning and rollback capability  
✅ **Resource management** - Kubernetes resource creation via Helm  

---

# 🔬 **EXPERIMENT 4 – Database Custom Resource Definition (CRD)**

## 🎯 **Objective**
Create and use custom Kubernetes resources (CRD) to define a "Database" resource type, demonstrating Kubernetes extensibility.

## 📊 **Experiment Type:** Kubernetes Resource Extension

### **Files Included**

#### **1. CRD1.yaml**
**Location:** `EXP-4/CRD1.yaml`  
**Purpose:** Defines CustomResourceDefinition for Database resource  
**Type:** Kubernetes API extension  
**Lines:** 30

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.mycompany.com
spec:
  group: mycompany.com
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                engine:
                  type: string
                version:
                  type: string
                storage:
                  type: string
  scope: Namespaced
  names:
    plural: databases
    singular: database
    kind: Database
    shortNames:
      - db
```

**Breakdown:**

| Field | Value | Purpose |
|---|---|---|
| `apiVersion` | `apiextensions.k8s.io/v1` | CRD API version |
| `kind` | `CustomResourceDefinition` | Resource type |
| `metadata.name` | `databases.mycompany.com` | CRD identifier (must be plural) |
| `spec.group` | `mycompany.com` | API group name |
| `spec.names.kind` | `Database` | Resource kind name |
| `spec.names.plural` | `databases` | Plural form for CLI |
| `spec.names.singular` | `database` | Singular form |
| `spec.names.shortNames` | `[db]` | Abbreviated name |
| `spec.scope` | `Namespaced` | Scope (Namespaced or Cluster) |

**Schema Properties:**
- `engine` (string) - Database engine type (MySQL, PostgreSQL, etc.)
- `version` (string) - Database version
- `storage` (string) - Storage size allocation

---

#### **2. obj.yaml**
**Location:** `EXP-4/obj.yaml`  
**Purpose:** Instance of Database custom resource  
**Type:** Custom resource object  
**Lines:** 10

```yaml
apiVersion: mycompany.com/v1
kind: Database
metadata:
  name: my-db
spec:
  engine: mysql
  version: "8.0"
  storage: "20Gi"
```

**Breakdown:**

| Field | Value | Purpose |
|---|---|---|
| `apiVersion` | `mycompany.com/v1` | Custom API version |
| `kind` | `Database` | Custom resource kind |
| `metadata.name` | `my-db` | Resource instance name |
| `spec.engine` | `mysql` | Database engine |
| `spec.version` | `8.0` | MySQL version 8.0 |
| `spec.storage` | `20Gi` | 20 Gigabytes storage |

---

### **🛠️ Deployment Workflow**

#### **Step 1: Apply CRD Definition**
```bash
cd EXP-4
kubectl apply -f CRD1.yaml
```
**Purpose:** Registers Database resource type in Kubernetes  
**Output:** `customresourcedefinition.apiextensions.k8s.io/databases.mycompany.com created`

#### **Step 2: Verify CRD Registration**
```bash
kubectl get crds
```
**Shows:** All registered CRDs  
**Output:** Lists `databases.mycompany.com`

#### **Alternative Verification:**
```bash
kubectl get crds | grep databases
kubectl describe crd databases.mycompany.com
```

#### **Step 3: Create Database Instance**
```bash
kubectl apply -f obj.yaml
```
**Purpose:** Creates actual Database resource  
**Output:** `database.mycompany.com/my-db created`

#### **Step 4: View Database Resource**
```bash
kubectl get database
# or use short name
kubectl get db
```
**Shows:** All Database instances  
**Output:** Lists my-db with creation timestamp

#### **Step 5: Detailed Resource Information**
```bash
kubectl describe database my-db
```
**Shows:** Full resource details, specs, and events

#### **Step 6: Delete Resources**
```bash
# Delete instance first
kubectl delete database my-db

# Then delete CRD
kubectl delete crd databases.mycompany.com
```

---

### **📝 Key Learning Points**

✅ **CRD concept** - Extending Kubernetes API with custom resources  
✅ **Schema validation** - OpenAPI v3 schema for resource validation  
✅ **API groups** - Organizing custom resources by group  
✅ **Resource instances** - Creating objects from CRD definitions  
✅ **Namespacing** - Resources scoped to namespaces  

---

# 🔬 **EXPERIMENT 5 – CronTask Custom Resource Definition (CRD)**

## 🎯 **Objective**
Create a custom Kubernetes resource for scheduled tasks (CronTask), extending Kubernetes to support scheduled job definitions.

## 📊 **Experiment Type:** Kubernetes Custom Resource Extension

### **Files Included**

#### **1. myapp.yaml**
**Location:** `EXP-5/myapp.yaml`  
**Purpose:** Defines CustomResourceDefinition for CronTask resource  
**Type:** Kubernetes API extension  
**Lines:** 28

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: crontasks.mycompany.com
spec:
  group: mycompany.com
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                schedule:
                  type: string
                task:
                  type: string
  scope: Namespaced
  names:
    plural: crontasks
    singular: crontask
    kind: CronTask
    shortNames:
      - ct
```

**Breakdown:**

| Field | Value | Purpose |
|---|---|---|
| `metadata.name` | `crontasks.mycompany.com` | CRD identifier |
| `spec.names.kind` | `CronTask` | Resource type name |
| `spec.names.plural` | `crontasks` | Plural form |
| `spec.names.shortNames` | `[ct]` | Abbreviated form |
| `spec.scope` | `Namespaced` | Resource scope |

**Schema Properties:**
- `schedule` (string) - Cron schedule expression (e.g., "0 * * * *")
- `task` (string) - Task name or description

---

#### **2. obj1.yaml**
**Location:** `EXP-5/obj1.yaml`  
**Purpose:** Instance of CronTask custom resource  
**Type:** Custom resource object  
**Lines:** 9

```yaml
apiVersion: mycompany.com/v1
kind: CronTask
metadata:
  name: my-hourly-backup
spec:
  schedule: "0 * * * *"
  task: "backup"
```

**Breakdown:**

| Field | Value | Purpose |
|---|---|---|
| `apiVersion` | `mycompany.com/v1` | Custom API version |
| `kind` | `CronTask` | Custom resource kind |
| `metadata.name` | `my-hourly-backup` | Task instance name |
| `spec.schedule` | `0 * * * *` | Runs every hour at 0 minutes |
| `spec.task` | `backup` | Task operation: backup |

**Schedule Breakdown (Cron Format):**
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

### **🛠️ Deployment Workflow**

#### **Step 1: Apply CronTask CRD**
```bash
cd EXP-5
kubectl apply -f myapp.yaml
```
**Purpose:** Registers CronTask resource type  
**Output:** `customresourcedefinition.apiextensions.k8s.io/crontasks.mycompany.com created`

#### **Step 2: Verify CRD**
```bash
kubectl get crds | grep crontask
```
**Shows:** CronTask CRD registration

#### **Step 3: Create CronTask Instance**
```bash
kubectl apply -f obj1.yaml
```
**Purpose:** Creates scheduled task resource  
**Output:** `crontask.mycompany.com/my-hourly-backup created`

#### **Step 4: List CronTasks**
```bash
kubectl get crontask
# or use short name
kubectl get ct
```
**Shows:** All CronTask instances

#### **Step 5: Detailed View**
```bash
kubectl describe crontask my-hourly-backup
```
**Shows:** Full CronTask details

#### **Step 6: Edit CronTask**
```bash
kubectl edit crontask my-hourly-backup
```
**Purpose:** Modify task schedule or name inline

#### **Step 7: Delete CronTask**
```bash
# Delete instance
kubectl delete crontask my-hourly-backup

# Delete CRD
kubectl delete crd crontasks.mycompany.com
```

---

### **🔄 Common Cron Expressions**

| Schedule | Expression | Purpose |
|---|---|---|
| Every minute | `* * * * *` | Runs every minute |
| Every hour | `0 * * * *` | Runs at minute 0 of every hour |
| Every day | `0 0 * * *` | Runs at 00:00 daily |
| Every Monday | `0 0 * * 1` | Runs at 00:00 on Mondays |
| Every 1st | `0 0 1 * *` | Runs on first day of month |
| Hourly backup | `0 * * * *` | (This experiment's schedule) |

---

### **📝 Key Learning Points**

✅ **CRD extensibility** - Custom resource definitions for domain-specific types  
✅ **Scheduled tasks** - Representing cron-like workloads in Kubernetes  
✅ **Schema validation** - Enforcing structure via OpenAPI schemas  
✅ **Resource lifecycle** - Create, read, update, delete operations  
✅ **Cron expressions** - Standard scheduling syntax  

---

# 🔬 **EXPERIMENT 6 – Control-plane & Data-plane Architecture**

## 🎯 **Objective**
Simulate distributed architecture with control-plane managing policies and data-planes executing tasks across multiple namespaces, demonstrating Kubernetes multi-namespace communication.

## 📊 **Experiment Type:** Distributed Architecture Simulation

### **Architecture Overview**

```
┌─────────────────────────────────────┐
│       Control-Plane (cp)            │
├─────────────────────────────────────┤
│ ┌──────────────────────────────────┐│
│ │ cp-manager Pod (httpd)           ││
│ │ - Manages policies               ││
│ │ - Serves via Service (cp-api)    ││
│ └──────────────────────────────────┘│
│ ┌──────────────────────────────────┐│
│ │ cp-policies ConfigMap            ││
│ │ - policyA: Log activity          ││
│ │ - policyB: Report status         ││
│ └──────────────────────────────────┘│
└─────────────────────────────────────┘
         │
         │ (Service DNS: cp-api.cp.svc.cluster.local)
         │
    ┌────┴──────┬─────────────┐
    │           │             │
┌───▼──────┐┌──▼──────┐┌─────▼──────┐
│Data-Plane│Data-Plane│Data-Plane  │
│  Node-1  │ Node-2   │  Node-3     │
├─────────┤├──────────┤├────────────┤
│dp-agent │ dp-agent  │dp-agent    │
│(busybox)│ (busybox) │(busybox)   │
└─────────┘└──────────┘└────────────┘
```

### **Files Included**

#### **1. cp-config.yaml**
**Location:** `EXP-6/cp-config.yaml`  
**Purpose:** ConfigMap for control-plane policies  
**Type:** Kubernetes ConfigMap  
**Lines:** 11

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cp-policies
  namespace: cp
data:
  policyA: "Log all data-plane activity"
  policyB: "Report status every 10 seconds"
```

**Purpose:**
- Centralized policy storage
- Referenced by control-plane and data-plane
- Easy policy updates without Pod restart

**Data Fields:**
| Key | Value | Purpose |
|---|---|---|
| `policyA` | Log all data-plane activity | Logging policy |
| `policyB` | Report status every 10 seconds | Reporting frequency |

---

#### **2. cp-manager.yaml**
**Location:** `EXP-6/cp-manager.yaml`  
**Purpose:** Control-plane manager pod  
**Type:** Kubernetes Pod  
**Lines:** 15

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cp-manager
  namespace: cp
  labels:
    app: cp-manager
spec:
  containers:
  - name: manager
    image: httpd
    ports:
      - containerPort: 80
```

**Breakdown:**

| Field | Value | Purpose |
|---|---|---|
| `metadata.namespace` | `cp` | Control-plane namespace |
| `metadata.labels.app` | `cp-manager` | Service selector label |
| `spec.containers[0].image` | `httpd` | Apache HTTP Server |
| `spec.containers[0].ports` | `80` | Listens on port 80 |

**Purpose:**
- Central management point
- Serves control policies
- Apache HTTP Server for simple web interface

---

#### **3. cp-service.yaml**
**Location:** `EXP-6/cp-service.yaml`  
**Purpose:** Service exposing control-plane API  
**Type:** Kubernetes Service  
**Lines:** 12

```yaml
apiVersion: v1
kind: Service
metadata:
  name: cp-api
  namespace: cp
spec:
  selector:
    app: cp-manager
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

**Breakdown:**

| Field | Value | Purpose |
|---|---|---|
| `metadata.name` | `cp-api` | Service name |
| `metadata.namespace` | `cp` | Control-plane namespace |
| `spec.selector.app` | `cp-manager` | Selects cp-manager pods |
| `spec.ports[0].port` | `80` | Service port |
| `spec.ports[0].targetPort` | `80` | Pod port |
| `spec.ports[0].protocol` | `TCP` | Protocol |

**DNS Name:** `cp-api.cp.svc.cluster.local`

**Purpose:**
- Stable endpoint for control-plane access
- Load balancing across manager pods
- Internal cluster DNS resolution

---

#### **4. dp-agent.yaml**
**Location:** `EXP-6/dp-agent.yaml`  
**Purpose:** Data-plane agent pod  
**Type:** Kubernetes Pod  
**Lines:** 13

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dp-agent
  labels:
    role: data-plane
spec:
  containers:
  - name: dp-agent
    image: busybox
    command: ["sh", "-c", "while true; do echo 'Data-plane node running'; sleep 5; done"]
```

**Breakdown:**

| Field | Value | Purpose |
|---|---|---|
| `metadata.labels.role` | `data-plane` | Identification label |
| `spec.containers[0].image` | `busybox` | Lightweight Linux container |
| `spec.containers[0].command` | `while loop` | Continuous reporting |

**Command Analysis:**
```bash
while true; do
  echo 'Data-plane node running'  # Log message
  sleep 5                          # Wait 5 seconds
done
```

**Purpose:**
- Represents data-plane worker node
- Continuously reports status
- Can query control-plane via service DNS

---

### **🛠️ Deployment Workflow**

#### **Step 1: Create Namespaces**
```bash
kubectl create namespace cp
kubectl create namespace dp-node1
kubectl create namespace dp-node2
kubectl create namespace dp-node3
kubectl get ns
```

**Verifies:**
- `cp` (control-plane)
- `dp-node1`, `dp-node2`, `dp-node3` (data-planes)

#### **Step 2: Deploy Control-plane Components**
```bash
cd EXP-6

# Apply ConfigMap
kubectl apply -f cp-config.yaml

# Apply Manager Pod
kubectl apply -f cp-manager.yaml

# Apply Service
kubectl apply -f cp-service.yaml

# Verify control-plane
kubectl get pods -n cp
kubectl get svc -n cp
kubectl get configmap -n cp
```

**Expected Output:**
```
NAME         READY   STATUS    RESTARTS   AGE
cp-manager   1/1     Running   0          2m
```

#### **Step 3: Deploy Data-plane Agents**
```bash
# Deploy to each data-plane namespace
kubectl apply -f dp-agent.yaml -n dp-node1
kubectl apply -f dp-agent.yaml -n dp-node2
kubectl apply -f dp-agent.yaml -n dp-node3

# Verify data-planes
kubectl get pods -n dp-node1
kubectl get pods -n dp-node2
kubectl get pods -n dp-node3
```

#### **Step 4: Test Cross-namespace Communication**

**From data-plane to control-plane:**
```bash
# Enter data-plane pod
kubectl exec -it -n dp-node1 dp-agent -- sh

# Inside pod, query control-plane
wget -qO- http://cp-api.cp.svc.cluster.local
```

**Expected Output:** Apache HTTP Server default page

**DNS Resolution Test:**
```bash
# Inside dp-agent pod
nslookup cp-api.cp.svc.cluster.local
```

#### **Step 5: View Pod Logs**

**Control-plane logs:**
```bash
kubectl logs -n cp cp-manager
```

**Data-plane logs:**
```bash
kubectl logs -n dp-node1 dp-agent
```

**Watch data-plane output:**
```bash
kubectl logs -n dp-node1 dp-agent -f
```

#### **Step 6: Cleanup**

**Delete namespaces (removes all resources):**
```bash
kubectl delete namespace cp
kubectl delete namespace dp-node1
kubectl delete namespace dp-node2
kubectl delete namespace dp-node3
```

---

### **🔄 Communication Flow**

```
┌─────────────────────────────────────────────────────────┐
│  Data-plane Pod (dp-node1)                              │
├─────────────────────────────────────────────────────────┤
│ 1. Make request to: cp-api.cp.svc.cluster.local         │
│ 2. Kubernetes DNS resolves to Service ClusterIP          │
│ 3. Service load-balances to cp-manager Pod             │
│ 4. Response returns to data-plane Pod                   │
└─────────────────────────────────────────────────────────┘
```

---

### **📝 Key Learning Points**

✅ **Multi-namespace architecture** - Logical separation of concerns  
✅ **Service DNS** - Internal cluster DNS for service discovery  
✅ **ConfigMap** - Centralized configuration management  
✅ **Cross-namespace communication** - Services accessible cluster-wide  
✅ **Distributed systems** - Control-plane coordinating data-planes  
✅ **Pod-to-Pod networking** - Kubernetes networking fundamentals  

---

## 🎓 **Quick Reference Guide**

### **Docker Commands**

```bash
# Image management
docker build -t image:tag .
docker tag image:tag repo/image:tag
docker push repo/image:tag
docker pull repo/image:tag
docker images
docker rmi image:tag

# Container management
docker run -p host:container -d image:tag
docker ps
docker ps -a
docker exec -it container /bin/sh
docker logs container
docker stop container
docker rm container
```

### **Kubernetes Commands**

```bash
# CRD management
kubectl apply -f file.yaml
kubectl get crds
kubectl describe crd name
kubectl delete crd name

# Resource management
kubectl get resource-type
kubectl describe resource-type name
kubectl edit resource-type name
kubectl delete resource-type name

# Namespace management
kubectl create namespace name
kubectl get ns
kubectl apply -f file.yaml -n namespace

# Pod inspection
kubectl exec -it pod -- sh
kubectl logs pod
kubectl logs pod -f
```

### **Helm Commands**

```bash
# Repository management
helm repo add name url
helm repo update
helm search repo chart

# Release management
helm install name chart
helm upgrade name chart
helm rollback name revision
helm uninstall name
helm list
```

---

## 📚 **Experiment Summary Table**

| Experiment | Type | Key Technology | Objective |
|---|---|---|---|
| EXP-1 | Container | Docker, Python, Flask | Build and containerize Python app |
| EXP-2 | Container | Docker, Nginx | Deploy pre-built Docker image |
| EXP-3 | Kubernetes | Helm, Kubernetes | Package management for K8s |
| EXP-4 | Kubernetes | CRD, Custom Resources | Extend K8s API with Database resource |
| EXP-5 | Kubernetes | CRD, Custom Resources | Extend K8s API with CronTask resource |
| EXP-6 | Kubernetes | Namespaces, Services | Distributed architecture simulation |

---

## 🎯 **Next Steps & Recommendations**

1. **Execute each experiment sequentially** - Start with EXP-1, progress to EXP-6
2. **Modify examples** - Change image names, ports, configurations for learning
3. **Add error handling** - Explore what happens with invalid YAML
4. **Scale up** - Increase replicas, add more namespaces
5. **Monitor resources** - Use `kubectl top` to watch resource usage
6. **Create variations** - Combine concepts from multiple experiments

---

**Document Version:** 1.0  
**Last Updated:** November 13, 2025  
**Status:** ✅ Complete and ready for reference

# Docker & Kubernetes Lab – Complete Reference (Experiments 1–6)

This document provides **detailed explanations, commands, code files, and procedures** for all Docker & Kubernetes lab experiments.

---

# #️⃣ **EXPERIMENT 1 – Building a Python Flask App Using Docker**

## 🎯 **Aim**
To build a Docker image for a Flask application using VS Code and run it in a container.

---

## 📁 **Files Required**

### **1. Dockerfile**
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --upgrade pip && pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```

### **2. app.py**
```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return 'Hello, World from Docker!'

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0')
```

### **3. requirements.txt**
```
Flask==2.0.1
numpy==1.20.2
pandas==1.3.5
requests==2.25.1
Werkzeug==2.0.3
```

---

## 🛠️ **Commands**

### **Check Docker Version**
```
docker --version
```

### **Login to Docker Hub**
```
docker login
```

### **Build Image**
```
docker build -t startup/flaskapp:v1 .
```

### **Run Container**
```
docker run -p 8000:8000 -d startup/flaskapp:v1
```

### **List Containers**
```
docker ps
```

### **Enter Container Shell**
```
docker exec -it <container-name> /bin/sh
```

### **Stop & Remove Container**
```
docker stop <container-name>
docker rm <container-name>
```

### **Remove Image**
```
docker rmi <image-id>
```

---

## 🚀 **Tag & Push Image to Docker Hub (Important for Exam)**

### **Tag**
```
docker tag startup/flaskapp:v1 yourusername/flaskapp:v1
```

### **Push**
```
docker push yourusername/flaskapp:v1
```

### **Verify**
```
docker search yourusername/flaskapp
```

---

# #️⃣ **EXPERIMENT 2 – Building Web App Using Nginx from DockerHub**

## 🎯 **Aim**
To deploy an Nginx web server using DockerHub images.

---

## 🛠️ **Commands**

### **1. List Images**
```
docker images
```

### **2. Pull Nginx Image**
```
docker pull nginx:latest
```

### **3. Run Nginx**
```
docker run nginx:latest
```

### **4. Port Binding**
```
docker run -p 9000:80 -d nginx:latest
```

### **5. View Running Containers**
```
docker ps -a
```

---

# #️⃣ **EXPERIMENT 3 – Deploying a Web App Using Helm**

## 🎯 **Aim**
To deploy applications in Kubernetes using Helm charts.

---

## ⚙️ **Prerequisites**
- Kubernetes enabled in Docker Desktop  
- Helm installed via Chocolatey  

---

## 🛠️ **Commands**

### **Enable Kubernetes and Verify Node**
```
kubectl get nodes
```

### **Install Helm**
```
choco install kubernetes-helm
```

### **Add Bitnami Repo**
```
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### **Search for Web App Chart**
```
helm search repo wordpress
```

### **Install WordPress**
```
helm install my-wordpress bitnami/wordpress
kubectl get all
```

### **Check Services**
```
kubectl get svc
```

### **Upgrade Release**
```
helm upgrade my-wordpress bitnami/wordpress
```

### **Get URL**
```
minikube service my-wordpress --url
```

### **Rollback Version**
```
helm rollback my-wordpress 1
```

### **Uninstall Chart**
```
helm uninstall my-wordpress
```

---

# #️⃣ **EXPERIMENT 4 – Creating a Database Custom Resource Definition (CRD)**

## 🎯 **Aim**
To create a custom Kubernetes resource called **Database** using a CRD.

---

## 📄 **CRD File – CRD1.yaml**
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

## 🛠️ **Apply CRD**
```
kubectl apply -f CRD1.yaml
kubectl get crds
```

---

## 📄 **Custom Resource File – obj.yaml**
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

## 🛠️ **Apply**
```
kubectl apply -f obj.yaml
kubectl get database
```

---

# #️⃣ **EXPERIMENT 5 – Creating a CronTask CRD**

## 🎯 **Aim**
To define and use a custom Kubernetes resource for scheduled tasks.

---

## 📄 **CRD – myapp.yaml**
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

## 🛠️ **Apply CRD**
```
kubectl apply -f myapp.yaml
kubectl get crds
```

---

## 📄 **Custom Resource – obj1.yaml**
```yaml
apiVersion: mycompany.com/v1
kind: CronTask
metadata:
  name: my-hourly-backup
spec:
  schedule: "0 * * * *"
  task: "backup"
```

## 🛠️ **Apply**
```
kubectl apply -f obj1.yaml
kubectl get crontask
```

---

# #️⃣ **EXPERIMENT 6 – Control-plane & Data-plane Architecture Using Namespaces**

## 🎯 **Aim**
To simulate control-plane and data-plane communication across namespaces.

---

## 🛠️ **Step 1 – Create Namespaces**
```
kubectl create namespace cp
kubectl create namespace dp-node1
kubectl create namespace dp-node2
kubectl create namespace dp-node3
kubectl get ns
```

---

## 🛠️ **Step 2 – Control-plane Pod (cp-manager.yaml)**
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

Apply:
```
kubectl apply -f cp-manager.yaml
kubectl get pods -n cp
```

---

## 🛠️ **Step 3 – ConfigMap (cp-config.yaml)**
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

Apply:
```
kubectl apply -f cp-config.yaml
```

---

## 🛠️ **Step 4 – Data-plane Agent (dp-agent.yaml)**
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

Apply to all namespaces:
```
kubectl apply -f dp-agent.yaml -n dp-node1
kubectl apply -f dp-agent.yaml -n dp-node2
kubectl apply -f dp-agent.yaml -n dp-node3
```

---

## 🛠️ **Step 5 – Control-plane Service (cp-service.yaml)**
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

Apply:
```
kubectl apply -f cp-service.yaml
```

---

## 🛠️ **Step 6 – Test Communication**
### Enter pod:
```
kubectl exec -it -n dp-node1 dp-agent -- sh
```

### Inside pod:
```
wget -qO- http://cp-api.cp.svc.cluster.local
```

---

# 🎉 **END OF DOCUMENT – You are fully prepared for the lab exam!**


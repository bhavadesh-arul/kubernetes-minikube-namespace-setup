

# 🚀 Kubernetes Task – Minikube Setup & Namespace Exploration

## 📌 Task Description

Setup **Minikube** on local system, install required tools, and explore **creating namespaces**.

### **Tech Stack Used**

* WSL2 (Ubuntu 24.04)
* Docker Engine
* Minikube
* Kubectl

---

# ✅ Step 1 — Installed Docker

Installed Docker using the official installation script:

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker bhava
newgrp docker
```

Verified Docker:

```bash
docker version
docker run hello-world
```

---

# ✅ Step 2 — Installed kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

---

# ✅ Step 3 — Installed Minikube

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube version
```

---

# ✅ Step 4 — Started Minikube Cluster

```bash
minikube start --driver=docker --cpus=2 --memory=4096
```

Verified Kubernetes Node:

```bash
kubectl get nodes
```

---

# ✅ Step 5 — Explored Namespaces

### Listed all namespaces:

```bash
kubectl get namespaces
```

### Created custom namespaces:

```bash
kubectl create namespace dev-ns
kubectl create namespace test-ns
```


# 📷 Screenshots Included

1. **Minikube start successful output**
2. **kubectl get nodes** showing minikube node
3. **kubectl get namespaces** with custom namespaces

---

# 🎉 Task Completed Successfully!

Minikube cluster is running, namespaces created

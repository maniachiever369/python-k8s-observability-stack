# Custom Python Microservice Cluster & Observability Architecture

A production-grade, highly resilient microservice cluster infrastructure built with **Python** and orchestrated using **Infrastructure as Code (IaC)** principles in Kubernetes. 

## 🏗️ Architectural Layout
- **Application Layer:** Custom **Python HTTP Web Server** running inside container instances natively listening on port `5000`.
- **Orchestration Platform:** Kubernetes managed locally via **Kind** (Kubernetes-in-Docker) configured with 3x replicas.
- **Resource Constraints:** Enforced `Burstable` QoS resource ceilings (64Mi-128Mi RAM / 250m-500m CPU limits) to ensure container stability.
- **Network Engine:** Kubernetes **ClusterIP Service** mapping port `80` requests directly down to application targets.

---

## 🚀 Instant Replication Guide (For Future Use)

### 1. Compile the Custom Container Image
When you want to spin this up again from scratch, enter this folder and build the Docker runtime layer:
```bash
docker build -t my-python-app:v1 .
```

### 2. Launch Infrastructure and Cache the Asset
Initialize a local cluster and inject your compiled image directly into the Kind worker node control plane cache:
```bash
# Create cluster
kind create cluster

# Load the local image into the cluster nodes
kind load docker-image my-python-app:v1
```

### 3. Deploy the Orchestration Engine
Apply the declarative configuration blueprint to launch your 3 self-healing app pods and internal load balancer:
```bash
kubectl apply -f python-app-config.yaml
```

### 4. Open the Application
Establish an external port-forwarding bridge from your cluster service straight to your Mac browser:
```bash
kubectl port-forward service/my-python-service 8080:80
```
Open your browser and navigate to **`http://localhost:8080`**. Refresh the page to watch the automated load balancer distribute traffic across different container pods live!

---

## 🧼 Cleaning Up Your Mac
When you finish testing and want to reclaim your laptop's RAM and battery life, run this clean-up line:
```bash
kind delete cluster
```

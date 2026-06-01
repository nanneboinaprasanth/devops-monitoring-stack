# 🚀 Monitoring Stack Startup Guide

This document provides a quick, structured summary of how to set up, start, and tear down the DevOps Monitoring Stack.

## 1. Prerequisites
- **Docker** and **Docker Compose** installed on your system.
- *(Optional)* A running **Kubernetes** cluster and `kubectl` configured (only if you intend to deploy to K8s).

---

## 2. Local Setup & Startup (Docker)

The fastest way to get started locally is using the provided scripts or standard Docker Compose commands.

### Startup Command
```bash
docker compose up -d
```

### 📍 Accessing Services
Once the startup completes, the services will be running on your local machine:

| Service | URL | Default Credentials |
| :--- | :--- | :--- |
| **Grafana** | [http://localhost:3000](http://localhost:3000) | `admin` / `admin` |
| **Prometheus** | [http://localhost:9090](http://localhost:9090) | *(None)* |
| **Alertmanager** | [http://localhost:9093](http://localhost:9093) | *(None)* |
| **Loki** | [http://localhost:3100](http://localhost:3100) | *(None)* |
| **Node Exporter** | [http://localhost:9100/metrics](http://localhost:9100/metrics)| *(None)* |

> **Note:** Grafana is fully pre-provisioned. The datasources and the "Node Exporter Overview" dashboard will be available automatically on first login.

### 🛑 Local Teardown
To stop the local containers:
```bash
docker compose down
```
*(To also remove the persistent data volumes, use `docker compose down -v`)*

---

## 3. Kubernetes Setup (Alternative)

If you prefer to run the stack in a Kubernetes cluster, use the included manifest files.

### Deploy the Stack
```bash
kubectl apply -f kubernetes/
```

### Access Services
To access the services locally, you will need to set up port-forwarding:

```bash
# Forward Grafana
kubectl -n monitoring port-forward svc/grafana 3000:3000

# Forward Prometheus
kubectl -n monitoring port-forward svc/prometheus 9090:9090
```

### 🛑 Kubernetes Teardown
To cleanly remove all deployed Kubernetes resources:
```bash
kubectl delete -f kubernetes/
```

# Kubernetes Multi-Tier Application Deployment

Production-style deployment of a multi-tier application on Kubernetes, covering frontend, backend, and database layers as separate microservices. Demonstrates real-world Kubernetes architecture with inter-service communication and persistent storage.

---

## 🛠️ Tech Stack

- **Kubernetes** — container orchestration
- **Docker** — containerization of each tier
- **kubectl** — deployment and management
- **Kubernetes Secrets & ConfigMaps** — configuration management

---

## 🏗️ Architecture

```
                    ┌─────────────────┐
         Internet → │    Frontend      │  (React / HTML)
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    Backend API   │  (Node / Python)
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    Database      │  (MySQL / PostgreSQL)
                    └─────────────────┘
```

Each tier runs as an independent Kubernetes Deployment with its own Service for internal communication.

---

## 📁 Project Structure

```
Kubernetes_Multi-Tier-Application/
├── frontend/
│   ├── Dockerfile
│   └── deployment.yaml
├── backend/
│   ├── Dockerfile
│   └── deployment.yaml
├── database/
│   ├── deployment.yaml
│   └── pvc.yaml              # Persistent Volume Claim for data
├── configmap.yaml            # Environment configuration
└── secret.yaml               # Sensitive credentials (base64)
```

---

## ☸️ Kubernetes Resources Used

| Resource | Purpose |
|---|---|
| `Deployment` | Manages replicas for each tier |
| `Service (ClusterIP)` | Internal communication between tiers |
| `Service (NodePort/LB)` | Exposes frontend externally |
| `PersistentVolumeClaim` | Persistent database storage |
| `ConfigMap` | Non-sensitive environment variables |
| `Secret` | Database credentials and API keys |

---

## 🚀 Deployment

```bash
# Deploy database first
kubectl apply -f database/

# Deploy backend
kubectl apply -f backend/

# Deploy frontend
kubectl apply -f frontend/

# Verify all pods are running
kubectl get pods
kubectl get services
```

---

## 💡 Key Concepts Demonstrated

- **Microservices architecture** — each tier is independently deployable and scalable
- **Inter-service communication** — services discover each other via Kubernetes DNS
- **Persistent storage** — database data survives pod restarts via PVC
- **Secrets management** — credentials stored as Kubernetes Secrets, not hardcoded
- **Horizontal scaling** — replica count adjustable per tier independently

---

## 🔗 Related Projects

- [Kubernetes-CI-CD](https://github.com/tahoorshah/Kubernetes-CI-CD) — Kubernetes with automated CI/CD
- [AWS-ECS](https://github.com/tahoorshah/AWS-ECS) — Multi-tier deployment on AWS ECS Fargate

---

## 📝 Author

**Syed Tahoor Ali Shah**
- GitHub: [@tahoorshah](https://github.com/tahoorshah)
- Medium: [@tahoorshah](https://medium.com/@tahoorshah)
- LinkedIn: [syedtahooralishah](https://linkedin.com/in/syedtahooralishah)

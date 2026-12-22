# End-to-End CI/CD & Monitoring for a 3-Tier Application

An end-to-end DevOps project that containerizes a **3-tier application** (Nginx frontend, Java/Maven backend, MySQL database), ships it through an **automated Jenkins CI/CD pipeline**, and runs it on a **multi-node Kubernetes (kind) cluster hosted on AWS EC2** — with a full **Prometheus + Grafana observability stack** deployed alongside it.

Every push to `main` can trigger: compile → test → package → image build → registry push → cluster deployment → rolling restart, with **zero manual steps and zero downtime**.

---

## Architecture

```mermaid
flowchart LR
    Dev[Developer push] --> GH[GitHub repo]
    GH -->|webhook / poll| J[Jenkins on AWS]
    J -->|mvn compile / test / package| J
    J -->|docker compose build & push| DH[(Docker Hub)]
    J -->|scp manifests + kubectl apply via SSH| EC2
    subgraph EC2[AWS EC2 — kind cluster: 1 control-plane + 2 workers]
        FE[Frontend Deployment<br/>NodePort 30080 → host :80]
        BE[Backend Deployment<br/>ClusterIP :8080]
        DB[(MySQL Deployment<br/>ClusterIP :3306 + PVC)]
        FE --> BE --> DB
    end
    DH -->|image pull| EC2
    subgraph MON[monitoring namespace]
        P[Prometheus<br/>NodePort 30090]
        G[Grafana<br/>NodePort 30300]
        NE[node-exporter DaemonSet]
    end
    P -->|scrape| NE
    P -->|scrape| EC2
    G --> P
```

**Network security model:** only the frontend is exposed externally (NodePort). Backend ↔ database traffic stays on internal **ClusterIP** services, minimizing the external attack surface.

---

## 🧰 Tech Stack

| Layer | Tools |
|---|---|
| Application | HTML/Nginx (frontend), Java + Maven (backend), MySQL 8.0 (database) |
| Containerization | Docker, Docker Compose |
| Orchestration | Kubernetes (kind), multi-node cluster on AWS EC2 |
| CI/CD | Jenkins declarative pipeline, SSH Agent, Maven quality gates |
| Registry | Docker Hub |
| Observability | Prometheus, Grafana, node-exporter (DaemonSet), RBAC-scoped monitoring namespace |
| Cloud | AWS EC2, security groups |

---

## 📁 Repository Structure

```
CICD-Jenkins-EC2/
├── backend/                  # Java/Maven backend + Dockerfile
├── frontend/                 # Static frontend served by Nginx + Dockerfile
├── k8s/
│   ├── frontend.yml          # Deployment + NodePort Service (30080)
│   ├── backend.yml           # Deployment + ClusterIP Service (8080)
│   ├── database.yml          # MySQL Deployment + ClusterIP Service + PVC
│   └── secrets.yml           # db-secret (credentials injected via envFrom)
├── monitoring/
│   ├── 01-namespace-rbac.yml         # monitoring namespace + RBAC
│   ├── 02-prometheus-configmap.yml   # scrape configuration
│   ├── 03-prometheus-deployment.yml  # Prometheus + NodePort 30090
│   ├── 04-node-exporter.yml          # host-metrics DaemonSet
│   └── 05-grafana-deployment.yml     # Grafana + NodePort 30300 + datasource
├── docker-compose.yml        # local build/run of all three tiers
├── Jenkinsfile               # declarative CI/CD pipeline
└── .gitignore
```

---

## 🔁 CI/CD Pipeline (Jenkins)

The declarative pipeline defines **7 explicit stages** (Jenkins shows **8** in the UI, including the implicit `Declarative: Checkout SCM` stage):

| # | Stage | What happens |
|---|---|---|
| 1 | Checkout Code | `checkout scm` from GitHub |
| 2 | Build | `mvn clean compile` — fails fast on compile errors |
| 3 | Test | `mvn test` — pipeline aborts on test failures |
| 4 | Package | `mvn package -DskipTests` (tests already gated in stage 3) |
| 5 | Docker Build | `docker compose build` for frontend + backend images |
| 6 | Push to Docker Hub | `withCredentials` login + `docker compose push` (secrets masked in logs) |
| 7 | Deploy to Kubernetes | `sshagent` → `scp` manifests to EC2 → `kubectl apply -f monitoring/` → `kubectl apply -f k8s/` → `kubectl rollout restart` for zero-downtime updates |

**Required Jenkins credentials:**

| Credential ID | Type | Purpose |
|---|---|---|
| `dockerhub-creds` | Username/Password | Docker Hub login & push |
| `ec2-ssh-keys` | SSH private key | Deploy to the EC2-hosted cluster |

**Required Jenkins tool:** Maven configured under the name `MAVEN3`.

---

## ⚙️ Setup

### 1. Provision the cluster host (AWS EC2)
Ubuntu instance with Docker, `kind`, and `kubectl` installed. Open ports **80, 30090, 30300** (and 22 for SSH) in the security group.

### 2. Create the multi-node kind cluster
Save as `kind-config.yaml` on the EC2 host:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080   # frontend
        hostPort: 80
      - containerPort: 30090   # Prometheus
        hostPort: 30090
      - containerPort: 30300   # Grafana
        hostPort: 30300
  - role: worker
  - role: worker
```

```bash
kind create cluster --name cicd-cluster --config kind-config.yaml
kubectl get nodes
```

### 3. Configure Jenkins
- Install plugins: **Pipeline**, **SSH Agent**, **Git**.
- Add the two credentials above; configure Maven tool `MAVEN3`.
- Update `EC2_IP` / `EC2_USER` in the `Jenkinsfile` `environment` block to your instance.
- (Optional) Add a GitHub webhook for push-triggered builds.

### 4. Deploy
Trigger the Jenkins pipeline — or apply manually:

```bash
kubectl apply -f k8s/
kubectl apply -f monitoring/
kubectl rollout status deployment/frontend deployment/backend
```

### 5. Run locally (no Kubernetes)
```bash
docker compose up -d --build
# frontend → http://localhost:80   backend → http://localhost:8081
```

---

## 🌐 Access Endpoints

| Service | URL | Notes |
|---|---|---|
| Application | `http://<EC2-PUBLIC-IP>/` | host port 80 → NodePort 30080 |
| Prometheus | `http://<EC2-PUBLIC-IP>:30090` | targets & scrape health |
| Grafana | `http://<EC2-PUBLIC-IP>:30300` | dashboards (admin / admin123 — change for real use) |

---

## 📊 Observability Stack

- **Dedicated `monitoring` namespace** with least-privilege **RBAC** for Prometheus service discovery.
- **Prometheus** scrape config delivered via ConfigMap (cluster + host targets).
- **node-exporter DaemonSet** — CPU, memory, disk, and network metrics from *every* node.
- **Grafana** with the Prometheus datasource pre-provisioned, so dashboards work on first boot.

---

## 🔐 Security Practices

- DB credentials live in a Kubernetes **Secret** (`secrets.yml`) and are injected via `envFrom` — never baked into images.
- Jenkins secrets are injected at runtime with **`withCredentials`** (masked console logs); cluster access uses **`sshagent`** keys.
- Backend and database are **ClusterIP-only** — unreachable from the public internet.
- ⚠️ `secrets.yml` uses plaintext `stringData` for lab simplicity; production would use Sealed Secrets / External Secrets / SOPS.

---

## ♻️ Zero-Downtime & Rollback

```bash
kubectl rollout restart deployment/frontend deployment/backend   # rolling update
kubectl rollout status  deployment/backend                      # verify health
kubectl rollout undo    deployment/backend                      # instant rollback
```

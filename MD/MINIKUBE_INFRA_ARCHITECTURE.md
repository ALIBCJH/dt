# DT Minikube Infrastructure Architecture

## 1) Executive Summary

This document explains the Kubernetes architecture implemented for DT on Minikube in a presentation-friendly way.

What is already proven in your environment:

- Frontend is exposed via NodePort and reachable in browser
- Frontend proxies API calls to backend service
- Backend talks to PostgreSQL over internal service networking
- Backend runs with `replicas: 5`
- Database uses persistent storage (PVC)
- Pod self-healing works (deleted pods are recreated)

---

## 2) Architecture at a Glance (Simple View)

```mermaid
flowchart LR
    U[Users]
    F[Frontend\nNodePort Service]
    A[Backend API\nClusterIP Service]
    D[PostgreSQL\nClusterIP Service + PVC]

    U --> F
    F --> A
    A --> D
```

Use this diagram first for non-technical audiences: **Users -> Frontend -> Backend -> Database**.

---

## 3) Full Kubernetes Topology (Namespace `dt-dev`)

```mermaid
flowchart TB
    User[Browser]

    subgraph Cluster[Minikube Cluster]
      subgraph NS[Namespace: dt-dev]
        FE_SVC[Service: dev-frontend-service\nType: NodePort :30966]
        FE_DEP[Deployment: dev-frontend-app\nreplicas: 1]

        BE_SVC[Service: dev-backend-service\nType: ClusterIP :8000]
        BE_DEP[Deployment: dev-backend-app\nreplicas: 5]

        DB_SVC[Service: dev-postgres\nType: ClusterIP :5432]
        DB_DEP[Deployment: dev-postgres\nreplicas: 1]
        DB_PVC[PVC: dev-postgres-pvc]
      end
    end

    User --> FE_SVC
    FE_SVC --> FE_DEP
    FE_DEP -->|/api| BE_SVC
    BE_SVC --> BE_DEP
    BE_DEP --> DB_SVC
    DB_SVC --> DB_DEP
    DB_DEP --> DB_PVC
```

---

## 4) 2-Node Decomposition (Presentation Model)

For presentation, we decompose into two logical nodes:

- **App Node**: frontend + backend API
- **Data Node**: PostgreSQL + storage

> In local Minikube this can be logical separation. In production this maps naturally to real node pools.

```mermaid
flowchart LR
    subgraph APP[Node B - Application Node]
      FE_POD[Frontend Pod\nNginx + SPA]
      BE_PODS[5 Backend Pods\nDjango + Gunicorn]
      FE_POD -->|proxy /api| BE_PODS
    end

    subgraph DATA[Node A - Data Node]
      PG_POD[PostgreSQL Pod]
      PG_VOL[Persistent Volume]
      PG_POD --> PG_VOL
    end

    BE_PODS -->|SQL :5432| PG_POD
```

---

## 5) App Node Internal Decomposition

```mermaid
flowchart TB
    subgraph AppNode[App Node Internals]
      FE[Frontend Pod\n- Serves static UI\n- Proxies /api/*]
      FE_SVC[Frontend Service\nNodePort]
      BE_SVC[Backend Service\nClusterIP]
      BE1[Backend Pod 1]
      BE2[Backend Pod 2]
      BE3[Backend Pod 3]
      BE4[Backend Pod 4]
      BE5[Backend Pod 5]

      FE_SVC --> FE
      FE --> BE_SVC
      BE_SVC --> BE1
      BE_SVC --> BE2
      BE_SVC --> BE3
      BE_SVC --> BE4
      BE_SVC --> BE5
    end
```

---

## 6) Data Node Internal Decomposition

```mermaid
flowchart TB
    subgraph DataNode[Data Node Internals]
      DB_SVC[Postgres Service\nClusterIP :5432]
      DB_POD[Postgres Pod\n- SQL engine\n- pg_trgm extension enabled]
      PVC[PersistentVolumeClaim\ndev-postgres-pvc]
      PV[PersistentVolume\nDisk-backed storage]

      DB_SVC --> DB_POD
      DB_POD --> PVC
      PVC --> PV
    end
```

---

## 7) Networking Breakdown (Node + Pod Level)

### 7.2 Service Discovery and Load Balancing

```mermaid
flowchart TB
    FE[Frontend Pod]
    SVC[Service: dev-backend-service]
    B1[Backend Pod A]
    B2[Backend Pod B]
    B3[Backend Pod C]
    B4[Backend Pod D]
    B5[Backend Pod E]

    FE -->|HTTP /api| SVC
    SVC --> B1
    SVC --> B2
    SVC --> B3
    SVC --> B4
    SVC --> B5
```

This shows why scaling backend works: traffic enters one Service and is distributed across healthy pods.

---

## 8) Request Flow (Business View)

```mermaid
sequenceDiagram
    autonumber
    participant User as User
    participant FE as Frontend (NodePort)
    participant Nginx as Frontend Pod
    participant API as Backend Service
    participant BE as Backend Pod
    participant DB as PostgreSQL

    User->>FE: Open app page
    FE->>Nginx: Return SPA assets
    Nginx-->>User: UI renders

    User->>FE: Login / API action
    FE->>Nginx: /api/* request
    Nginx->>API: Proxy request
    API->>BE: Route to healthy backend pod
    BE->>DB: Read/write data
    DB-->>BE: Data result
    BE-->>User: JSON response
```

---

## 9) Self-Healing Demonstration (Clear, Step-by-Step)

### 9.1 What happens when a backend pod is killed

```mermaid
flowchart LR
    S1[1. Initial state\n5/5 backend pods ready]
    S2[2. One backend pod deleted\nNow 4/5]
    S3[3. ReplicaSet detects mismatch\nDesired=5, Actual=4]
    S4[4. Scheduler places a new pod]
    S5[5. New pod starts\nReadiness probe runs]
    S6[6. Pod becomes Ready\nBack to 5/5]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6
```

### 9.2 Why users usually do not notice

```mermaid

```

Service endpoints are updated dynamically, so traffic continues to available pods while replacement completes.

---

## 10) Control Plane Reconciliation (Advanced but Presenter-Friendly)

```mermaid
flowchart TD
    Desired[Desired spec\nreplicas=5]
    API[API Server]
    Ctrl[Controller Manager\nDeployment + ReplicaSet]
    Sched[Scheduler]
    Kubelet[Kubelet]
    Actual[Actual pods]

    Desired --> API --> Ctrl --> Sched --> Kubelet --> Actual
    Actual -->|status updates| API
```

Key message for the team: **Kubernetes continuously compares desired vs actual state and fixes drift automatically**.

---

## 11) Current Service Exposure Model

- Frontend: `dev-frontend-service` (`NodePort`) - public entry point
- Backend: `dev-backend-service` (`ClusterIP`) - internal only
- Database: `dev-postgres` (`ClusterIP`) - internal only
- Storage: `dev-postgres-pvc` for durable PostgreSQL data

This design keeps database private while exposing only the application entry layer.

---

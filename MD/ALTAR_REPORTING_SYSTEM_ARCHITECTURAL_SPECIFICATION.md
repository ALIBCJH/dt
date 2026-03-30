# Altar Reporting System: Architectural Specification

## 1) Project Summary

The Altar Reporting System is a multi-tenant, role-based platform for the Ministry of Repentance. It supports structured reporting of revival activities, member onboarding, and visitor tracking across local, regional, and global levels while enforcing compliance with the Data Protection Act of 2019.

---

## 2) User Hierarchy & Role Scoping

To prevent role overlap challenges (where senior clergy hold multiple positions), the platform combines standard role-based access with Attribute-Based Access Control (ABAC).

### 2.1 Role Matrix

| Role           | Scope (Jurisdiction)     | Primary Responsibilities                                                    |
| -------------- | ------------------------ | --------------------------------------------------------------------------- |
| Super User     | System-wide              | Developers/Engineers; system maintenance, seeding, and technical governance |
| Global Admin   | Country-level            | Senior Archbishops; high-level oversight and country analytics              |
| Regional Admin | Region / Multiple Altars | Archbishops/Bishops; oversight for several altars or regions                |
| Local Admin    | Specific Altar(s)        | Pastors/Overseers; daily operational management                             |
| Correspondent  | Altar or Regional        | Drafting and viewing revival activity reports only                          |

### 2.2 Dual-Role Logic (ABAC + Role Aggregation)

Users are not constrained to one role. A single `user_id` can be associated with multiple scoped permissions.

**Example:** If Archbishop Francis is a Regional Admin for **Central** and a Local Admin for **Nyeri Altar**, one JWT carries both permission sets. The UI then allows context switching without a second login.

```mermaid
flowchart LR
    U[User: Archbishop Francis] --> M[Identity Service]
    M --> R1[Role: Regional Admin\nScope: Central]
    M --> R2[Role: Local Admin\nScope: Nyeri Altar]
    R1 --> T[JWT Token Claims]
    R2 --> T
    T --> V[Context Toggle in UI]
    V --> A[Regional Dashboards]
    V --> B[Local Altar Operations]
```

---

## 3) Technical Architecture

### 3.1 Backend & Multi-Tenancy

- **Isolation logic:** Every query is filtered by `tenant_id` (altar or region identifier).
- **Guardrail example:** A Local Admin requesting members automatically gets `WHERE altar_id = X` (or equivalent policy filter), preventing cross-altar data leakage.

### 3.2 Asynchronous Processing

Use Celery + Redis for:

- Heavy PDF generation for senior clergy reports
- Automated anomaly alerts
- Database cleanup routines
- Sentinel uptime/worker health tasks

### 3.3 Security & Authentication

- **Zero Public Sign-Up:** No public register endpoint/button in web/mobile UI.
- **Pre-seeded Accounts:** Accounts are created by Super Users/Developers.
- **Secure Onboarding Links:** First-time password setup via one-time secure link.
- **JWT Sessions:** Stateless API session handling.
- **Mandatory 2FA for Admins:** SMS OTP or Authenticator App.
- **NGINX + Kong Gateway Chain:** NGINX handles TLS termination/compression, Kong enforces auth/rate-limit/ACL policies.
- **Rate Limiting:** Enforced at Kong for DDoS and brute-force mitigation.

### 3.4 API Latency Optimization Strategy (Django + Next.js)

To minimize user-perceived latency and backend load, the platform applies the following performance controls:

1. **Pagination**
  - Split large datasets into page-sized responses.
  - Django REST Framework pagination is mandatory on list endpoints.

2. **Sparse Fieldsets (Field Filtering)**
  - Frontend requests only required fields (for example `fields=id,name,status`).
  - Serializer allow-lists prevent leakage of non-required/sensitive attributes.

3. **Gzip/Brotli Compression**
  - NGINX compresses JSON and text responses before transfer.
  - Reduces wire-size and improves delivery on constrained mobile networks.

4. **Caching (Redis/CDN)**
  - Redis stores hot API responses/query fragments.
  - CDN handles edge caching for static/public assets and optimized media.

5. **Conditional Requests (ETags)**
  - Read-heavy endpoints return ETag/Last-Modified.
  - Clients use revalidation (`If-None-Match`) to receive `304 Not Modified` when unchanged.

6. **Image Optimization**
  - Next.js serves responsive images via modern formats (WebP/AVIF) when supported.
  - Avoids over-sized media transfer (e.g., 4K image to low-resolution device).

7. **Debouncing & Throttling**
  - UI interactions (search/filter/scroll) are rate-controlled in Next.js.
  - Prevents request storms from rapid user input.

8. **Lazy Loading**
  - Defer loading below-the-fold data/components/images until needed.
  - Reduces first-contentful and interactive load costs.

### 3.5 Anomaly Detection (Deep Learning Layer)

- **Behavioral baseline:** Learns normal activity/reporting frequencies.
- **Detection trigger:** Flags impossible or extreme behavior (e.g., suspicious spikes, unrealistic counts).
- **Automated response:** Freezes the account and alerts Super Users for review.

### 3.6 Fault Tolerance & Resilience Patterns

Failure is expected in distributed systems. The platform is designed to fail gracefully by containing faults, enforcing bounded waits, and guaranteeing duplicate-safe writes.

#### A) Circuit Breaker (Cascading Failure Prevention)

- **Problem addressed:** A failing dependency (database replica, external OTP provider, report worker API) can trigger thread exhaustion if every request keeps trying.
- **Pattern behavior:**
  - **Closed:** traffic flows normally while success rate is healthy.
  - **Open:** downstream calls are short-circuited (fast-fail) after configured failure threshold.
  - **Half-Open:** limited probe traffic checks service recovery.
- **Placement:**
  - Kong upstream health checks/circuit-breaker behavior for route-level protection.
  - Django service clients for any outbound dependency calls.
- **Fallback strategy:** return deterministic degraded responses (for example: cached/stale read, queued operation, or explicit `503 Service Unavailable` with retry guidance).

#### B) Retries & Timeouts (Resource Protection)

- **Problem addressed:** Slow dependencies can consume all worker slots and degrade the entire platform.
- **Timeout baseline:**
  - NGINX upstream timeout budget to prevent edge connection pile-up.
  - Kong connect/read/write timeouts per upstream route.
  - Django DB/API client timeouts for every outbound call (no unbounded blocking).
- **Retry baseline:**
  - Retry only transient faults: timeout, network reset, `429`, `502`, `503`, `504`.
  - Use exponential backoff with jitter to avoid synchronized retry storms.
  - Enforce retry caps and total deadline budget per request.
- **Safety rule:** non-idempotent mutations are not retried unless idempotency guarantees are active.

#### C) Idempotency (Exactly-Once Effect for Retries)

- **Problem addressed:** duplicate submissions from user double-clicks, network retries, and mobile reconnects.
- **Design:**
  - Client sends `Idempotency-Key` for protected write endpoints.
  - Django computes request fingerprint (method + route + payload hash + tenant context).
  - Redis stores key + fingerprint + canonical response for TTL window.
- **Outcome semantics:**
  - same key + same fingerprint => replay previous success response
  - same key + different fingerprint => reject with conflict to prevent inconsistent replay
- **High-value targets:** report submission/approval, member conversion flows, account freeze/unfreeze commands.

```mermaid
flowchart TB
    A[Incoming Request] --> B{Circuit State}
    B -- Closed --> C[Call Downstream Service]
    C --> D{Success?}
    D -- Yes --> E[Return Normal Response]
    D -- No --> F[Increment Failure Counter]
    F --> G{Threshold Exceeded?}
    G -- No --> C
    G -- Yes --> H[Open Circuit]
    B -- Open --> I[Fail Fast / Fallback]
    H --> J[Cooldown Timer]
    J --> K[Half-Open Probe]
    K --> L{Probe Success?}
    L -- Yes --> M[Close Circuit]
    L -- No --> H
```

```mermaid
sequenceDiagram
    participant U as User/Client
    participant N as NGINX
    participant K as Kong
    participant D as Django API
    participant R as Redis (Idempotency)
    participant X as Downstream Dependency

    U->>N: POST write request + Idempotency-Key
    N->>K: Proxy with timeout budget
    K->>D: Forward request
    D->>R: Check key + fingerprint
    alt First request
        R-->>D: Not found
        D->>X: Execute with timeout
        alt Timeout/transient failure
            X-->>D: timeout / 503
            D->>D: Retry with exponential backoff + jitter
            D->>X: Retry (bounded attempts)
        end
        X-->>D: Success
        D->>R: Store response snapshot (TTL)
        D-->>K: 200/201 success
    else Duplicate replay (same key)
        R-->>D: Existing response snapshot
        D-->>K: Return stored deterministic response
    else Key reuse with different payload
        R-->>D: Fingerprint mismatch
        D-->>K: 409 conflict
    end
    K-->>N: Response
    N-->>U: Final response
```

```mermaid
flowchart TB
    subgraph Clients
      W[Web App]
      M[Mobile App]
    end

    W --> N[NGINX Edge\nTLS + Compression]
    M --> N

    N --> K[Kong Gateway\nAuth + ACL + Rate Limit]
    K --> A[Auth Service\nJWT + 2FA]
    K --> B[Application API\nRBAC + ABAC + Tenant Filter]

    CDN[(CDN)] --> N
    B --> RC[(Redis Cache)]
    B --> D[(Primary Database\nMulti-tenant Data)]

    B --> Q[Redis Queue]
    Q --> C[Celery Workers]
    C --> R[Report Generator PDF]
    C --> S[Sentinel/Health Jobs]

    B --> L[DL Anomaly Engine]
    L --> F[Freeze Account]
    L --> NS[Notify Super Users]
```

```mermaid
flowchart LR
    U[User on Next.js App] --> I[Debounced Search / Lazy Views]
    I --> E[NGINX + Kong]
    E --> H{Redis Cache Hit?}
    H -- Yes --> J[Serve Cached + Compressed Response]
    H -- No --> K[Django Query + Serialize]
    K --> T[ETag Added]
    T --> C[Compressed Response]
    C --> U
```

---

## 4) Data Points & Schema

### 4.1 Core Entities

- **Members:** name, gender, residence, phone, marital_status, consent_status, consent_form_id
- **Visitors:** name, gender, origin_altar, phone, marital_status, reason_for_visit (optional)
- **Reports:** revival activities, attendance counts, and spiritual milestones

### 4.2 Consent & Compliance (Data Protection Act, 2019)

- **Physical-to-Digital Link:** Each member record maps to a physical consent form ID.
- **Audit Logging:** Every `view`, `edit`, and `delete` is logged with timestamp + `user_id`.

```mermaid
erDiagram
    MEMBERS {
      uuid member_id PK
      string name
      string gender
      string residence
      string phone
      string marital_status
      boolean consent_status
      string consent_form_id
      uuid tenant_id
    }

    VISITORS {
      uuid visitor_id PK
      string name
      string gender
      string origin_altar
      string phone
      string marital_status
      string reason_for_visit
      uuid tenant_id
    }

    REPORTS {
      uuid report_id PK
      string report_type
      int attendance_count
      string milestones
      datetime created_at
      uuid tenant_id
      uuid created_by
    }

    AUDIT_LOGS {
      uuid log_id PK
      string action
      datetime occurred_at
      uuid user_id
      string target_entity
      uuid target_id
      uuid tenant_id
    }

    MEMBERS ||--o{ REPORTS : contributes_to
    VISITORS ||--o{ REPORTS : informs
```

---

## 5) Monitoring & Visualization

### 5.1 System Health

- **Daemon/Sentinel:** Monitors worker/process health.
- **Developer dashboard:** Real-time visibility for 500 errors, latency spikes, queue depth, and worker failures.

### 5.2 Clergy Dashboard

- **Visualization stack:** Embedded BI (e.g., Chart.js or Metabase).
- **Key metrics:**
  - Growth trends over time
  - Regional activity heatmaps
  - Visitor-to-member conversion rates

---

## 6) System Functionality (UI Flow)

### 6.1 Local Admin View

- Attendance register (quick service entry)
- Member onboarding and offboarding/transfer tracking
- Visitor log updates
- Revival activity report submission to Regional/Global levels

### 6.2 Correspondent View

- Restricted to report module only
- Can draft, edit, and submit church activity reports
- Cannot access sensitive member PII

```mermaid
flowchart LR
    LA[Local Admin] --> AR[Attendance Register]
    LA --> MM[Member Management]
    LA --> VL[Visitor Logs]
    LA --> RS[Submit Revival Report]
    RS --> RL[Regional/Global Review]

    C[Correspondent] --> DR[Draft Report]
    DR --> ER[Edit Report]
    ER --> SR[Submit Report]
    C -. no access .-> PII[Sensitive Member PII]
```

---

## 7) Implementation Roadmap

1. **Phase 1:** Database schema design (multi-tenant first)
2. **Phase 2:** API development with RBAC/ABAC enforcement
3. **Phase 3:** Pre-seeding tooling for Global/Regional Admin accounts
4. **Phase 4:** Deep Learning anomaly detection model training and tuning
5. **Phase 5:** Deployment to Google Play (Private/Internal track)

---

## Appendix: Key Design Principles

- **Security by default:** least privilege, no public onboarding, mandatory 2FA for admin roles
- **Tenant isolation:** all reads/writes constrained by tenant scope
- **Traceability:** comprehensive audit trails for accountability and compliance
- **Operational resilience:** async workers, monitoring, and automated anomaly response

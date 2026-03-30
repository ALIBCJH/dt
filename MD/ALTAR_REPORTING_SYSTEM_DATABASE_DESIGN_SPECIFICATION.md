# Altar Reporting System: Database Design Specification (Phase 1)

## 1) Purpose and Scope

This document explains, in simple language, how each API endpoint is handled at the database layer.

It is intentionally **Phase 1 (simple-first)**:

- Focus on clear endpoint-to-database behavior
- Keep schema modular and easy to evolve
- Optimize for correctness, auditability, and tenant isolation

It is aligned with:

- API Design Specification
- Architectural Specification


## 3) Phase 1 Database Building Blocks

### 3.1 Core Tables (Simple Starter Set)

- `users` – account profile and status
- `user_scope_roles` – which role(s) a user has in which altar/region/country
- `auth_challenges` – temporary 2FA challenge records
- `refresh_sessions` – refresh tokens/sessions
- `members` – member records (tenant-scoped)
- `visitors` – visitor records (tenant-scoped)
- `attendance_entries` – service attendance capture
- `reports` – revival and ministry reports
- `report_actions` – submit/approve transitions and notes
- `async_jobs` – background job state (e.g., PDF export)
- `audit_logs` – traceability of sensitive actions
- `anomaly_events` – suspicious behavior findings
- `account_freeze_cases` – freeze/unfreeze actions and reasons
- `system_health_snapshots` – health and queue metrics snapshots

### 3.2 Tenant Isolation Rule

Every business table includes `tenant_id` (or scope-equivalent) and all queries are filtered by it.

```mermaid
flowchart TB
    U[Authenticated User] --> X[Context Scope Selected]
    X --> Q[Query Builder]
    Q --> F[Auto Add tenant_id Filter]
    F --> R[(Only This Tenant's Data)]
```

---

## 4) Endpoint-to-Database Handling Matrix

## 4.1 Authentication & Session Endpoints

| # | Endpoint                      | What Happens in DB                                                    | Main Tables Touched                                                        |
| - | ----------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 1 | `POST /auth/login`          | Verify account exists + password hash, create temporary 2FA challenge | `users`, `auth_challenges`                                             |
| 2 | `POST /auth/2fa/verify`     | Validate challenge + OTP, create access context + refresh session     | `auth_challenges`, `users`, `user_scope_roles`, `refresh_sessions` |
| 3 | `POST /auth/token/refresh`  | Validate refresh token and issue updated session metadata             | `refresh_sessions`, `users`                                            |
| 4 | `POST /auth/password/setup` | Validate one-time setup token and store new password hash             | `users`                                                                  |
| 5 | `GET /auth/me`              | Load user profile + active scope permissions                          | `users`, `user_scope_roles`                                            |

```mermaid
sequenceDiagram
    participant U as User
    participant API as Django API
    participant DB as Database
    U->>API: Login / Verify / Refresh
    API->>DB: Read user/session/challenge
    DB-->>API: Validation result
    API->>DB: Write challenge or session updates
    API-->>U: Auth response
```

## 4.2 Context & Scope Endpoints

| # | Endpoint                  | What Happens in DB                                                       | Main Tables Touched                                                    |
| - | ------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| 6 | `GET /contexts`         | Read all scopes/roles assigned to current user                           | `user_scope_roles`                                                   |
| 7 | `POST /contexts/switch` | Validate requested scope + role, optionally persist active context token | `user_scope_roles`, `refresh_sessions` (optional context metadata) |

## 4.3 Member Endpoints

| #  | Endpoint                        | What Happens in DB                                            | Main Tables Touched         |
| -- | ------------------------------- | ------------------------------------------------------------- | --------------------------- |
| 8  | `POST /members`               | Insert new member profile under tenant                        | `members`, `audit_logs` |
| 9  | `GET /members`                | Read paginated/filterable member list                         | `members`                 |
| 10 | `GET /members/{id}`           | Read one member record by id + tenant                         | `members`                 |
| 11 | `PATCH /members/{id}`         | Update mutable member fields and track who changed what       | `members`, `audit_logs` |
| 12 | `POST /members/{id}/transfer` | Update member tenant/scope linkage and record transfer reason | `members`, `audit_logs` |

## 4.4 Visitor Endpoints

| #  | Endpoint                                  | What Happens in DB                                  | Main Tables Touched                       |
| -- | ----------------------------------------- | --------------------------------------------------- | ----------------------------------------- |
| 13 | `POST /visitors`                        | Insert visitor profile under tenant                 | `visitors`, `audit_logs`              |
| 14 | `GET /visitors`                         | Read paginated/filterable visitor list              | `visitors`                              |
| 15 | `PATCH /visitors/{id}`                  | Update visitor details and record change trail      | `visitors`, `audit_logs`              |
| 16 | `POST /visitors/{id}/convert-to-member` | Transaction: create member + mark visitor converted | `visitors`, `members`, `audit_logs` |

```mermaid
flowchart LR
    A[Visitor Conversion Request] --> B[Start DB Transaction]
    B --> C[Read Visitor Record]
    C --> D[Insert Member Record]
    D --> E[Mark Visitor as Converted]
    E --> F[Write Audit Log]
    F --> G[Commit]
```

## 4.5 Attendance, Reports, Export & Job Tracking

| #  | Endpoint                          | What Happens in DB                                     | Main Tables Touched                             |
| -- | --------------------------------- | ------------------------------------------------------ | ----------------------------------------------- |
| 17 | `POST /attendance/entries`      | Insert attendance counts for service date and scope    | `attendance_entries`, `audit_logs`          |
| 18 | `POST /reports/revival`         | Insert draft/created revival report content            | `reports`, `audit_logs`                     |
| 19 | `GET /reports`                  | Read paginated report list with filters                | `reports`                                     |
| 20 | `POST /reports/{id}/submit`     | Change report status to submitted + append action note | `reports`, `report_actions`, `audit_logs` |
| 21 | `POST /reports/{id}/approve`    | Change report status to approved + approval level/note | `reports`, `report_actions`, `audit_logs` |
| 22 | `POST /reports/{id}/export-pdf` | Create async export job and return job id              | `async_jobs`, `reports`                     |
| 23 | `GET /jobs/{id}`                | Read background job status/artifact URL                | `async_jobs`                                  |

```mermaid
sequenceDiagram
    participant U as User
    participant API as API
    participant DB as DB
    participant W as Worker
    U->>API: Export report PDF
    API->>DB: Create async job row
    API-->>U: job_id
    W->>DB: Poll pending jobs
    W->>DB: Update status + artifact URL
    U->>API: Check job status
    API->>DB: Read async_jobs
    API-->>U: Completed/Running/Failed
```

## 4.6 Analytics Endpoints

| #  | Endpoint                           | What Happens in DB                                                     | Main Tables Touched                                       |
| -- | ---------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------- |
| 24 | `GET /analytics/conversion-rate` | Aggregate converted visitors vs total visitors/members by period/scope | `visitors`, `members`, `reports` (optional context) |
| 25 | `GET /analytics/growth-trends`   | Aggregate historical counts over date ranges                           | `members`, `attendance_entries`, `reports`          |

## 4.7 Governance, Security & Monitoring Endpoints

| #  | Endpoint                              | What Happens in DB                                              | Main Tables Touched                                 |
| -- | ------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------- |
| 26 | `GET /audit-logs`                   | Read filtered audit events                                      | `audit_logs`                                      |
| 27 | `GET /anomalies`                    | Read anomaly detections and statuses                            | `anomaly_events`                                  |
| 28 | `POST /accounts/{user_id}/freeze`   | Mark account frozen and open/append freeze case record          | `users`, `account_freeze_cases`, `audit_logs` |
| 29 | `POST /accounts/{user_id}/unfreeze` | Mark account active and close/append freeze case resolution     | `users`, `account_freeze_cases`, `audit_logs` |
| 30 | `GET /monitoring/health`            | Read latest system health snapshots (queue depth, workers, API) | `system_health_snapshots`                         |

---

## 5) Endpoint Handling Patterns (Simple Rules)

### 5.1 Read Endpoints

- Use tenant and role filters first
- Apply pagination by default on list endpoints
- Use selective fields when requested (`fields=`)
- Prefer cached response for hot queries (Redis)

### 5.2 Write Endpoints

- Validate user scope before any mutation
- Use transaction for multi-step writes (e.g., conversion, approval transitions)
- Save audit event for sensitive changes
- For retry-prone operations, enforce `Idempotency-Key`

### 5.3 Idempotent Write Flow (Non-Technical View)

```mermaid
flowchart TB
    A[Client Sends Write Request<br/>with Idempotency-Key] --> B{Key Seen Before?}
    B -- No --> C[Run DB Change Once]
    C --> D[Store Key + Result]
    D --> E[Return Success]
    B -- Yes + Same Payload --> F[Return Previous Result]
    B -- Yes + Different Payload --> G[Return Conflict]
```

---

## 7) Phase 2: Logical Schema (Tables + Columns)

This section defines the initial schema for all entities currently used by the API endpoints.

### 7.1 Users (`users`)

| Data Point Label | Column Name        | Data Type    | Required | Description                           |
| ---------------- | ------------------ | ------------ | -------- | ------------------------------------- |
| User ID          | `id`             | UUID (PK)    | Yes      | Unique user identifier                |
| Tenant ID        | `tenant_id`      | UUID         | Yes      | Default/home tenant                   |
| Username         | `username`       | VARCHAR(80)  | Yes      | Unique login identity                 |
| Email            | `email`          | VARCHAR(160) | No       | Optional unique email                 |
| Phone Number     | `phone_number`   | VARCHAR(30)  | No       | Optional phone                        |
| Password Hash    | `password_hash`  | TEXT         | Yes      | Stored hash only                      |
| Display Name     | `display_name`   | VARCHAR(120) | Yes      | User-facing name                      |
| Account Status   | `status`         | VARCHAR(20)  | Yes      | `active`, `suspended`, `frozen` |
| 2FA Enabled      | `is_2fa_enabled` | BOOLEAN      | Yes      | Security flag                         |
| Last Login At    | `last_login_at`  | TIMESTAMP    | No       | Latest successful login               |
| Created At       | `created_at`     | TIMESTAMP    | Yes      | Record creation time                  |
| Updated At       | `updated_at`     | TIMESTAMP    | Yes      | Record update time                    |

### 7.2 User Roles by Scope (`user_scope_roles`)

| Data Point Label | Column Name    | Data Type             | Required | Description                        |
| ---------------- | -------------- | --------------------- | -------- | ---------------------------------- |
| Mapping ID       | `id`         | UUID (PK)             | Yes      | Unique mapping row                 |
| User ID          | `user_id`    | UUID (FK -> users.id) | Yes      | Who owns this role                 |
| Scope Type       | `scope_type` | VARCHAR(20)           | Yes      | `altar`, `region`, `country` |
| Scope ID         | `scope_id`   | UUID                  | Yes      | Jurisdiction id                    |
| Role Name        | `role_name`  | VARCHAR(30)           | Yes      | Local/regional/global role         |
| Default Context  | `is_default` | BOOLEAN               | Yes      | Default selected scope             |
| Active Flag      | `is_active`  | BOOLEAN               | Yes      | Soft revoke control                |
| Created At       | `created_at` | TIMESTAMP             | Yes      | Mapping creation time              |

### 7.3 Authentication Challenges (`auth_challenges`)

| Data Point Label | Column Name         | Data Type             | Required | Description                                        |
| ---------------- | ------------------- | --------------------- | -------- | -------------------------------------------------- |
| Challenge ID     | `id`              | UUID (PK)             | Yes      | Internal challenge id                              |
| Challenge Token  | `challenge_token` | VARCHAR(255)          | Yes      | Unique auth challenge token                        |
| User ID          | `user_id`         | UUID (FK -> users.id) | Yes      | User under verification                            |
| Method           | `method`          | VARCHAR(20)           | Yes      | `sms` or `totp`                                |
| Attempt Count    | `attempt_count`   | INT                   | Yes      | Current attempts                                   |
| Max Attempts     | `max_attempts`    | INT                   | Yes      | Allowed attempts                                   |
| Status           | `status`          | VARCHAR(20)           | Yes      | `pending`, `verified`, `expired`, `locked` |
| Expires At       | `expires_at`      | TIMESTAMP             | Yes      | Challenge expiry                                   |
| Verified At      | `verified_at`     | TIMESTAMP             | No       | Success time                                       |
| Created At       | `created_at`      | TIMESTAMP             | Yes      | Creation time                                      |

### 7.4 Refresh Sessions (`refresh_sessions`)

| Data Point Label   | Column Name            | Data Type             | Required | Description           |
| ------------------ | ---------------------- | --------------------- | -------- | --------------------- |
| Session ID         | `id`                 | UUID (PK)             | Yes      | Session row id        |
| User ID            | `user_id`            | UUID (FK -> users.id) | Yes      | Session owner         |
| Refresh Token Hash | `refresh_token_hash` | TEXT                  | Yes      | Hashed token value    |
| Device Info        | `device_info`        | JSONB                 | No       | Device metadata       |
| Active Scope ID    | `active_scope_id`    | UUID                  | No       | Current scope context |
| Active Role        | `active_role`        | VARCHAR(30)           | No       | Current role context  |
| IP Address         | `ip_address`         | VARCHAR(64)           | No       | Last known IP         |
| User Agent         | `user_agent`         | TEXT                  | No       | Client metadata       |
| Expires At         | `expires_at`         | TIMESTAMP             | Yes      | Expiry                |
| Revoked At         | `revoked_at`         | TIMESTAMP             | No       | Revocation time       |
| Created At         | `created_at`         | TIMESTAMP             | Yes      | Creation time         |

### 7.5 Members (`members`)

| Data Point Label  | Column Name           | Data Type             | Required | Description                               |
| ----------------- | --------------------- | --------------------- | -------- | ----------------------------------------- |
| Member ID         | `id`                | UUID (PK)             | Yes      | Unique member id                          |
| Tenant ID         | `tenant_id`         | UUID                  | Yes      | Tenant boundary                           |
| Full Name         | `full_name`         | VARCHAR(160)          | Yes      | Member full name                          |
| Gender            | `gender`            | VARCHAR(20)           | No       | Optional profile field                    |
| Residence         | `residence`         | VARCHAR(200)          | No       | Location detail                           |
| Phone Number      | `phone_number`      | VARCHAR(30)           | No       | Optional contact                          |
| Marital Status    | `marital_status`    | VARCHAR(30)           | No       | Optional profile field                    |
| Consent Status    | `consent_status`    | BOOLEAN               | Yes      | Compliance marker                         |
| Consent Form ID   | `consent_form_id`   | VARCHAR(80)           | No       | Physical form linkage                     |
| Member Status     | `status`            | VARCHAR(20)           | Yes      | `active`, `transferred`, `archived` |
| Source Visitor ID | `source_visitor_id` | UUID                  | No       | Set on conversion                         |
| Created By        | `created_by`        | UUID (FK -> users.id) | Yes      | Actor who created record                  |
| Created At        | `created_at`        | TIMESTAMP             | Yes      | Creation time                             |
| Updated At        | `updated_at`        | TIMESTAMP             | Yes      | Last update time                          |

### 7.6 Visitors (`visitors`)

| Data Point Label    | Column Name             | Data Type             | Required | Description                      |
| ------------------- | ----------------------- | --------------------- | -------- | -------------------------------- |
| Visitor ID          | `id`                  | UUID (PK)             | Yes      | Unique visitor id                |
| Tenant ID           | `tenant_id`           | UUID                  | Yes      | Tenant boundary                  |
| Full Name           | `full_name`           | VARCHAR(160)          | Yes      | Visitor full name                |
| Gender              | `gender`              | VARCHAR(20)           | No       | Optional profile field           |
| Origin Altar        | `origin_altar`        | VARCHAR(160)          | No       | Source congregation              |
| Phone Number        | `phone_number`        | VARCHAR(30)           | No       | Optional contact                 |
| Marital Status      | `marital_status`      | VARCHAR(30)           | No       | Optional profile field           |
| Reason for Visit    | `reason_for_visit`    | TEXT                  | No       | Visit context                    |
| Conversion Status   | `conversion_status`   | VARCHAR(20)           | Yes      | `not_converted`, `converted` |
| Converted Member ID | `converted_member_id` | UUID                  | No       | Linked member id                 |
| Created By          | `created_by`          | UUID (FK -> users.id) | Yes      | Actor who created record         |
| Created At          | `created_at`          | TIMESTAMP             | Yes      | Creation time                    |
| Updated At          | `updated_at`          | TIMESTAMP             | Yes      | Last update time                 |

### 7.7 Attendance Entries (`attendance_entries`)

| Data Point Label | Column Name        | Data Type             | Required | Description              |
| ---------------- | ------------------ | --------------------- | -------- | ------------------------ |
| Entry ID         | `id`             | UUID (PK)             | Yes      | Unique attendance record |
| Tenant ID        | `tenant_id`      | UUID                  | Yes      | Tenant boundary          |
| Service Date     | `service_date`   | DATE                  | Yes      | Date of service          |
| Service Type     | `service_type`   | VARCHAR(40)           | No       | Service classification   |
| Men Count        | `men_count`      | INT                   | Yes      | Non-negative count       |
| Women Count      | `women_count`    | INT                   | Yes      | Non-negative count       |
| Youth Count      | `youth_count`    | INT                   | Yes      | Non-negative count       |
| Children Count   | `children_count` | INT                   | Yes      | Non-negative count       |
| Total Count      | `total_count`    | INT                   | Yes      | Total attendance         |
| Recorded By      | `recorded_by`    | UUID (FK -> users.id) | Yes      | Actor who captured entry |
| Created At       | `created_at`     | TIMESTAMP             | Yes      | Creation time            |

### 7.8 Reports (`reports`)

| Data Point Label    | Column Name             | Data Type             | Required | Description                                          |
| ------------------- | ----------------------- | --------------------- | -------- | ---------------------------------------------------- |
| Report ID           | `id`                  | UUID (PK)             | Yes      | Unique report id                                     |
| Tenant ID           | `tenant_id`           | UUID                  | Yes      | Tenant boundary                                      |
| Report Type         | `report_type`         | VARCHAR(40)           | Yes      | `revival` etc                                      |
| Period Start        | `period_start`        | DATE                  | No       | Report period start                                  |
| Period End          | `period_end`          | DATE                  | No       | Report period end                                    |
| Activities Summary  | `activities_summary`  | TEXT                  | No       | Narrative summary                                    |
| Milestones          | `milestones`          | TEXT                  | No       | Spiritual milestones                                 |
| Attendance Snapshot | `attendance_snapshot` | JSONB                 | No       | Embedded structured metrics                          |
| Status              | `status`              | VARCHAR(20)           | Yes      | `draft`, `submitted`, `approved`, `rejected` |
| Submitted At        | `submitted_at`        | TIMESTAMP             | No       | Submit time                                          |
| Approved At         | `approved_at`         | TIMESTAMP             | No       | Approval time                                        |
| Created By          | `created_by`          | UUID (FK -> users.id) | Yes      | Report creator                                       |
| Created At          | `created_at`          | TIMESTAMP             | Yes      | Creation time                                        |
| Updated At          | `updated_at`          | TIMESTAMP             | Yes      | Last update time                                     |

### 7.9 Report Actions (`report_actions`)

| Data Point Label | Column Name        | Data Type               | Required | Description                                      |
| ---------------- | ------------------ | ----------------------- | -------- | ------------------------------------------------ |
| Action ID        | `id`             | UUID (PK)               | Yes      | Unique action row                                |
| Report ID        | `report_id`      | UUID (FK -> reports.id) | Yes      | Parent report                                    |
| Action Type      | `action_type`    | VARCHAR(20)             | Yes      | `submit`, `approve`, `reject`, `comment` |
| Action Note      | `action_note`    | TEXT                    | No       | Optional note                                    |
| Approval Level   | `approval_level` | VARCHAR(30)             | No       | Workflow level                                   |
| Actor User ID    | `actor_user_id`  | UUID (FK -> users.id)   | Yes      | Action performer                                 |
| Action At        | `action_at`      | TIMESTAMP               | Yes      | Event time                                       |

### 7.10 Async Jobs (`async_jobs`)

| Data Point Label | Column Name       | Data Type             | Required | Description                                        |
| ---------------- | ----------------- | --------------------- | -------- | -------------------------------------------------- |
| Job ID           | `id`            | UUID (PK)             | Yes      | Unique job id                                      |
| Tenant ID        | `tenant_id`     | UUID                  | Yes      | Tenant boundary                                    |
| Job Type         | `job_type`      | VARCHAR(40)           | Yes      | Export/notification task type                      |
| Entity Type      | `entity_type`   | VARCHAR(40)           | No       | Related entity class                               |
| Entity ID        | `entity_id`     | UUID                  | No       | Related entity id                                  |
| Status           | `status`        | VARCHAR(20)           | Yes      | `queued`, `running`, `completed`, `failed` |
| Artifact URL     | `artifact_url`  | TEXT                  | No       | Output file link                                   |
| Error Message    | `error_message` | TEXT                  | No       | Failure detail                                     |
| Retry Count      | `retry_count`   | INT                   | Yes      | Number of retries                                  |
| Created By       | `created_by`    | UUID (FK -> users.id) | Yes      | Requesting actor                                   |
| Created At       | `created_at`    | TIMESTAMP             | Yes      | Queue time                                         |
| Updated At       | `updated_at`    | TIMESTAMP             | Yes      | Status update time                                 |

### 7.11 Audit Logs (`audit_logs`)

| Data Point Label | Column Name       | Data Type             | Required | Description                 |
| ---------------- | ----------------- | --------------------- | -------- | --------------------------- |
| Log ID           | `id`            | UUID (PK)             | Yes      | Unique log id               |
| Tenant ID        | `tenant_id`     | UUID                  | Yes      | Tenant boundary             |
| Actor User ID    | `actor_user_id` | UUID (FK -> users.id) | No       | Null for system events      |
| Action           | `action`        | VARCHAR(50)           | Yes      | Action label                |
| Target Entity    | `target_entity` | VARCHAR(40)           | Yes      | Impacted table/entity       |
| Target ID        | `target_id`     | UUID                  | No       | Impacted row id             |
| Request ID       | `request_id`    | UUID                  | No       | API correlation id          |
| Before State     | `before_state`  | JSONB                 | No       | Optional old value snapshot |
| After State      | `after_state`   | JSONB                 | No       | Optional new value snapshot |
| Occurred At      | `occurred_at`   | TIMESTAMP             | Yes      | Event time                  |

### 7.12 Anomaly Events (`anomaly_events`)

| Data Point Label | Column Name          | Data Type             | Required | Description                                                   |
| ---------------- | -------------------- | --------------------- | -------- | ------------------------------------------------------------- |
| Anomaly ID       | `id`               | UUID (PK)             | Yes      | Unique anomaly row                                            |
| Tenant ID        | `tenant_id`        | UUID                  | Yes      | Tenant boundary                                               |
| User ID          | `user_id`          | UUID (FK -> users.id) | No       | Related actor                                                 |
| Detection Type   | `detection_type`   | VARCHAR(50)           | Yes      | Pattern category                                              |
| Risk Score       | `risk_score`       | NUMERIC(5,2)          | Yes      | 0-100 score                                                   |
| Evidence Payload | `evidence_payload` | JSONB                 | No       | Detection context                                             |
| Status           | `status`           | VARCHAR(20)           | Yes      | `open`, `investigating`, `resolved`, `false_positive` |
| Raised At        | `raised_at`        | TIMESTAMP             | Yes      | Detection time                                                |
| Resolved At      | `resolved_at`      | TIMESTAMP             | No       | Closure time                                                  |
| Resolved By      | `resolved_by`      | UUID (FK -> users.id) | No       | Resolver                                                      |

### 7.13 Account Freeze Cases (`account_freeze_cases`)

| Data Point Label | Column Name        | Data Type             | Required | Description            |
| ---------------- | ------------------ | --------------------- | -------- | ---------------------- |
| Case ID          | `id`             | UUID (PK)             | Yes      | Unique case id         |
| Tenant ID        | `tenant_id`      | UUID                  | Yes      | Tenant boundary        |
| User ID          | `user_id`        | UUID (FK -> users.id) | Yes      | Frozen account         |
| Case Reference   | `case_reference` | VARCHAR(60)           | No       | Human case identifier  |
| Freeze Reason    | `freeze_reason`  | TEXT                  | Yes      | Why account was frozen |
| Frozen By        | `frozen_by`      | UUID (FK -> users.id) | Yes      | Actor                  |
| Frozen At        | `frozen_at`      | TIMESTAMP             | Yes      | Freeze time            |
| Unfreeze Note    | `unfreeze_note`  | TEXT                  | No       | Resolution note        |
| Unfrozen By      | `unfrozen_by`    | UUID (FK -> users.id) | No       | Actor                  |
| Unfrozen At      | `unfrozen_at`    | TIMESTAMP             | No       | Unfreeze time          |
| Status           | `status`         | VARCHAR(20)           | Yes      | `open`, `closed`   |

### 7.14 System Health Snapshots (`system_health_snapshots`)

| Data Point Label    | Column Name             | Data Type    | Required | Description                         |
| ------------------- | ----------------------- | ------------ | -------- | ----------------------------------- |
| Snapshot ID         | `id`                  | UUID (PK)    | Yes      | Unique snapshot id                  |
| Captured At         | `captured_at`         | TIMESTAMP    | Yes      | Measurement time                    |
| API Status          | `api_status`          | VARCHAR(20)  | Yes      | `healthy`, `degraded`, `down` |
| DB Status           | `db_status`           | VARCHAR(20)  | Yes      | `healthy`, `degraded`, `down` |
| Queue Depth         | `queue_depth`         | INT          | Yes      | Pending jobs                        |
| Worker Active Count | `worker_active_count` | INT          | Yes      | Active workers                      |
| Error Rate Percent  | `error_rate_percent`  | NUMERIC(5,2) | Yes      | Recent API error rate               |
| p95 Latency ms      | `p95_latency_ms`      | INT          | Yes      | Latency indicator                   |
| Notes               | `notes`               | TEXT         | No       | Optional comment                    |

### 7.15 Idempotency Keys (`idempotency_keys`)

| Data Point Label | Column Name         | Data Type    | Required | Description                   |
| ---------------- | ------------------- | ------------ | -------- | ----------------------------- |
| Key Row ID       | `id`              | UUID (PK)    | Yes      | Unique row id                 |
| Tenant ID        | `tenant_id`       | UUID         | Yes      | Tenant boundary               |
| Idempotency Key  | `idempotency_key` | VARCHAR(120) | Yes      | Client retry key              |
| Request Method   | `request_method`  | VARCHAR(10)  | Yes      | HTTP verb                     |
| Request Path     | `request_path`    | VARCHAR(200) | Yes      | Endpoint path                 |
| Payload Hash     | `payload_hash`    | VARCHAR(128) | Yes      | Payload fingerprint           |
| Response Status  | `response_status` | INT          | Yes      | Stored original response code |
| Response Body    | `response_body`   | JSONB        | No       | Stored deterministic body     |
| Expires At       | `expires_at`      | TIMESTAMP    | Yes      | TTL expiry                    |
| Created At       | `created_at`      | TIMESTAMP    | Yes      | Record time                   |

---

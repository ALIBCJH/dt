# Altar Reporting System: API Design Specification

## 1) Purpose and Scope

This document defines the REST API contract for the Altar Reporting System, aligned to:

- Multi-tenant data isolation (`tenant_id` / scope-based filtering)
- RBAC + ABAC with dual-role context switching
- No public sign-up, pre-seeded user onboarding
- 2FA for admin roles
- Audit logging and anomaly response controls

The API is designed for web and mobile clients via an API Gateways like Kong and nginx.

---

## 2) API Conventions

### 2.1 Base

- Base URL: `/v1`
- Protocol: HTTPS only
- Data format: `application/json; charset=utf-8`
- Time format: ISO-8601 UTC (`YYYY-MM-DDTHH:mm:ssZ`)
- IDs: UUID v4 (36 chars)

### 2.2 Required Headers (Authenticated Requests)

- `Authorization: Bearer <jwt>`
- `X-Request-Id: <uuid>`
- `X-Context-Scope: <scope_id>` (selected role context)
- `Content-Type: application/json`


### 2.4 Byte Estimate Method

Approximate byte sizes are estimated using:

- UTF-8 JSON payload size (field names + values + punctuation)
- Typical request headers (~1,150 bytes authenticated, ~180 bytes unauthenticated)
- Typical response headers (~280 bytes)

Values are practical averages and will vary with token length, name lengths, and pagination depth.

---

## 3) Endpoint Inventory (Summary)

| #  | Endpoint                             | Method | Primary Data Points              | Approx Request Bytes | Approx Response Bytes |
| -- | ------------------------------------ | ------ | -------------------------------- | -------------------: | --------------------: |
| 1  | `/auth/login`                      | POST   | username/phone, password         |                  360 |                   820 |
| 2  | `/auth/2fa/verify`                 | POST   | challenge_token, otp_code        |                1,360 |                 2,050 |
| 3  | `/auth/token/refresh`              | POST   | refresh_token                    |                1,300 |                 1,850 |
| 4  | `/auth/password/setup`             | POST   | setup_token, password            |                  440 |                   520 |
| 5  | `/auth/me`                         | GET    | token claims context             |                1,180 |                 1,700 |
| 6  | `/contexts`                        | GET    | available scopes + roles         |                1,180 |                 1,950 |
| 7  | `/contexts/switch`                 | POST   | target scope + role              |                1,280 |                 1,780 |
| 8  | `/members`                         | POST   | member profile + consent fields  |                1,620 |                 1,380 |
| 9  | `/members`                         | GET    | pagination + filters             |                1,300 |                 6,200 |
| 10 | `/members/{id}`                    | GET    | member details                   |                1,220 |                 1,480 |
| 11 | `/members/{id}`                    | PATCH  | mutable profile fields           |                1,460 |                 1,420 |
| 12 | `/members/{id}/transfer`           | POST   | destination altar + reason       |                1,420 |                 1,200 |
| 13 | `/visitors`                        | POST   | visitor profile + reason         |                1,540 |                 1,280 |
| 14 | `/visitors`                        | GET    | pagination + filters             |                1,280 |                 5,700 |
| 15 | `/visitors/{id}`                   | PATCH  | updates to visitor details       |                1,380 |                 1,260 |
| 16 | `/visitors/{id}/convert-to-member` | POST   | consent + new member mapping     |                1,460 |                 1,520 |
| 17 | `/attendance/entries`              | POST   | service date + attendance counts |                1,420 |                 1,100 |
| 18 | `/reports/revival`                 | POST   | activities, milestones, counts   |                1,980 |                 1,520 |
| 19 | `/reports`                         | GET    | report list filters + paging     |                1,300 |                 4,900 |
| 20 | `/reports/{id}/submit`             | POST   | submit note + status transition  |                1,260 |                 1,060 |
| 21 | `/reports/{id}/approve`            | POST   | approval note + level            |                1,280 |                 1,140 |
| 22 | `/reports/{id}/export-pdf`         | POST   | report id + format options       |                1,300 |                   980 |
| 23 | `/jobs/{id}`                       | GET    | async job status + artifact URL  |                1,220 |                 1,320 |
| 24 | `/analytics/conversion-rate`       | GET    | period + scope                   |                1,240 |                 2,450 |
| 25 | `/analytics/growth-trends`         | GET    | date range + granularity         |                1,260 |                 2,900 |
| 26 | `/audit-logs`                      | GET    | action filters + actor filters   |                1,300 |                 4,300 |
| 27 | `/anomalies`                       | GET    | flagged account events           |                1,220 |                 3,600 |
| 28 | `/accounts/{user_id}/freeze`       | POST   | reason + case ref                |                1,260 |                   980 |
| 29 | `/accounts/{user_id}/unfreeze`     | POST   | resolution note                  |                1,260 |                   980 |
| 30 | `/monitoring/health`               | GET    | service statuses, queue depth    |                1,180 |                 1,650 |

## Strategies to optimize our endpoints
 1. Pagination
What it is: Breaking a long list (e.g., 1,000 products) into smaller "pages" (e.g., 20 at a time).
Goal: Prevents the user from downloading a massive file all at once.

2. Sparse Fieldsets (Filtering)
What it is: Sending only the specific data fields the frontend needs (e.g., just name and price instead of the whole 50-column database row).
Goal: Reduces the "width" or weight of each individual JSON object.

3. Gzip/Brotli Compression
What it is: Zipping your JSON data into a tiny package at the NGINX level before it travels over the internet.
Goal: Shrinks the actual bytes sent over the wire by up to 80%.

4. Caching (Redis/CDN)
What it is: Storing a "copy" of a popular request in fast memory so the server doesn't have to talk to the database every single time.
Goal: Instant responses and less work for your Django server.

5. Conditional Requests (ETags)
What it is: The server tells the phone: "The data hasn't changed since your last visit." The phone then uses its saved copy.
Goal: Sends zero data for the body if the content is the same as before.

6. Image Optimization
What it is: Using modern formats like WebP and resizing images to fit the user's screen size (e.g., not sending a 4K photo to a tiny phone).
Goal: Eliminates the biggest "data bundle" killer in most apps.

7. Debouncing & Throttling
What it is: A frontend trick (in Next.js) that stops the app from sending an API request for every single keystroke in a search bar.
Goal: Reduces the total number of unnecessary requests hitting your backend.

8. Lazy Loading
What it is: Waiting to download data or images until the user actually scrolls down to see them.
Goal: Only uses data for what the user is currently looking at.


## 4) Endpoint Details


## 4.1 Authentication and Session APIs
## In this section we are going to have an api gateway for authentication, a good example is nginx and kong

### 1) POST `/auth/login`

**Purpose:** Validate credentials and issue 2FA challenge token.

**Request Data Points**

- `login_id` (string; email/phone/username)
- `password` (string)
- `device_info` (object: platform, app_version, ip_hint)

**Response Data Points**

- `challenge_token` (string)
- `requires_2fa` (boolean)
- `available_2fa_methods` (array)
- `expires_in_sec` (number)

**Estimated Payload**

- Request body: ~180 B
- Response body: ~540 B
- On-wire total: request ~360 B, response ~820 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant A as Auth Service
    participant D as User Store
    C->>G: POST /v1/auth/login
    G->>A: Forward credentials
    A->>D: Verify user + password hash
    D-->>A: User record + 2FA policy
    A-->>G: challenge_token
    G-->>C: 200 Login challenge
```

### 2) POST `/auth/2fa/verify`

**Purpose:** Complete login and issue access + refresh tokens.

**Request Data Points**

- `challenge_token` (string)
- `otp_code` (string)
- `method` (string: `sms` or `totp`)

**Response Data Points**

- `access_token` (JWT)
- `refresh_token` (opaque token)
- `expires_in_sec` (number)
- `user` (id, display_name)
- `contexts` (role-scope list)

**Estimated Payload**

- Request body: ~210 B
- Response body: ~1,770 B
- On-wire total: request ~1,360 B, response ~2,050 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant A as Auth Service
    participant O as OTP Provider
    C->>G: POST /v1/auth/2fa/verify
    G->>A: Verify challenge + OTP
    A->>O: Validate OTP
    O-->>A: OTP valid
    A-->>G: Access/refresh tokens + contexts
    G-->>C: 200 Authenticated session
```

### 3) POST `/auth/token/refresh`

**Purpose:** Renew expired/expiring access token.

**Request Data Points**

- `refresh_token` (string)

**Response Data Points**

- `access_token` (JWT)
- `expires_in_sec` (number)
- `issued_at` (timestamp)

**Estimated Payload**

- Request body: ~120 B
- Response body: ~1,570 B
- On-wire total: request ~1,300 B, response ~1,850 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant A as Auth Service
    participant S as Session Store
    C->>G: POST /v1/auth/token/refresh
    G->>A: Validate refresh token
    A->>S: Check token validity
    S-->>A: Active session
    A-->>G: New access token
    G-->>C: 200 Token refreshed
```

### 4) POST `/auth/password/setup`

**Purpose:** First-time password setup using secure onboarding link token.

**Request Data Points**

- `setup_token` (string)
- `new_password` (string)
- `confirm_password` (string)

**Response Data Points**

- `setup_completed` (boolean)
- `next_step` (`login`)

**Estimated Payload**

- Request body: ~260 B
- Response body: ~240 B
- On-wire total: request ~440 B, response ~520 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant A as Auth Service
    participant D as User Store
    C->>G: POST /v1/auth/password/setup
    G->>A: Validate setup token + password policy
    A->>D: Save password hash
    D-->>A: Updated user
    A-->>G: Setup success
    G-->>C: 200 Password configured
```

### 5) GET `/auth/me`

**Purpose:** Retrieve active user profile and authorization contexts.

**Request Data Points**

- Header claims (`Authorization`, `X-Context-Scope`)

**Response Data Points**

- `user` (id, name, phone, status)
- `active_context` (scope + role)
- `permissions` (array)

**Estimated Payload**

- Request body: ~0 B
- Response body: ~1,420 B
- On-wire total: request ~1,180 B, response ~1,700 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant I as Identity API
    participant D as User Store
    C->>G: GET /v1/auth/me
    G->>I: Validate JWT and scope
    I->>D: Load user + context grants
    D-->>I: User + permissions
    I-->>G: Profile response
    G-->>C: 200 User context
```

---

## 4.2 Context and Scope APIs

### 6) GET `/contexts`

**Purpose:** List all role-scope contexts available for current user.

**Request Data Points**

- Auth headers only

**Response Data Points**

- `contexts[]` with:
  - `scope_id`
  - `scope_type` (`altar`, `region`, `country`)
  - `scope_name`
  - `role`
  - `is_default`

**Estimated Payload**

- Request body: ~0 B
- Response body: ~1,670 B
- On-wire total: request ~1,180 B, response ~1,950 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant I as Identity API
    participant D as Grants Store
    C->>G: GET /v1/contexts
    G->>I: Request contexts for user
    I->>D: Query role-scope grants
    D-->>I: Context list
    I-->>G: Serialized contexts
    G-->>C: 200 Contexts
```

### 7) POST `/contexts/switch`

**Purpose:** Switch active context (role + scope) for subsequent requests.

**Request Data Points**

- `target_scope_id` (uuid)
- `target_role` (string)

**Response Data Points**

- `active_context`
- `scoped_permissions`
- `context_token` (optional short token)

**Estimated Payload**

- Request body: ~130 B
- Response body: ~1,500 B
- On-wire total: request ~1,280 B, response ~1,780 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant I as Identity API
    participant P as Policy Engine
    C->>G: POST /v1/contexts/switch
    G->>I: target_scope + role
    I->>P: Validate grant exists
    P-->>I: Grant valid + permissions
    I-->>G: Active context payload
    G-->>C: 200 Context switched
```

---

## 4.3 Member Management APIs

### 8) POST `/members`

**Purpose:** Register a new member with consent linkage.

**Request Data Points**

- `name`
- `gender`
- `residence`
- `phone`
- `marital_status`
- `consent_status` (boolean)
- `consent_form_id` (string)
- `notes` (optional)

**Response Data Points**

- `member_id`
- all persisted member fields
- `created_at`
- `created_by`

**Estimated Payload**

- Request body: ~470 B
- Response body: ~1,100 B
- On-wire total: request ~1,620 B, response ~1,380 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant M as Member Service
    participant D as Members DB
    participant A as Audit Log
    C->>G: POST /v1/members
    G->>M: Validate scope + payload
    M->>D: Insert member (tenant scoped)
    D-->>M: New member row
    M->>A: Log CREATE member
    M-->>G: Member created
    G-->>C: 201 Member record
```

### 9) GET `/members`

**Purpose:** List members with pagination and filters.

**Request Data Points**

- Query params: `page`, `page_size`, `search`, `gender`, `marital_status`

**Response Data Points**

- `items[]` (member summaries)
- `pagination` (`page`, `page_size`, `total`)
- `filters_applied`

**Estimated Payload**

- Request body: ~0 B
- Response body: ~5,920 B (assuming 20 records)
- On-wire total: request ~1,300 B, response ~6,200 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant M as Member Service
    participant D as Members DB
    C->>G: GET /v1/members?page=1&page_size=20
    G->>M: Apply tenant + ABAC filters
    M->>D: Select members by scope
    D-->>M: Paged members
    M-->>G: List + pagination
    G-->>C: 200 Members page
```

### 10) GET `/members/{id}`

**Purpose:** Retrieve member detail record.

**Request Data Points**

- Path: `member_id`

**Response Data Points**

- Full member profile
- consent metadata
- audit summary (last updated)

**Estimated Payload**

- Request body: ~0 B
- Response body: ~1,200 B
- On-wire total: request ~1,220 B, response ~1,480 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant M as Member Service
    participant D as Members DB
    C->>G: GET /v1/members/{member_id}
    G->>M: Validate scoped access
    M->>D: Fetch by id + tenant
    D-->>M: Member detail
    M-->>G: Member payload
    G-->>C: 200 Member details
```

### 11) PATCH `/members/{id}`

**Purpose:** Update mutable member fields.

**Request Data Points**

- Any of: `residence`, `phone`, `marital_status`, `notes`

**Response Data Points**

- Updated member record
- `updated_at`, `updated_by`

**Estimated Payload**

- Request body: ~310 B
- Response body: ~1,140 B
- On-wire total: request ~1,460 B, response ~1,420 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant M as Member Service
    participant D as Members DB
    participant A as Audit Log
    C->>G: PATCH /v1/members/{member_id}
    G->>M: Validate permissions
    M->>D: Update allowed fields
    D-->>M: Updated row
    M->>A: Log UPDATE member
    M-->>G: Updated payload
    G-->>C: 200 Member updated
```

### 12) POST `/members/{id}/transfer`

**Purpose:** Transfer member to another altar/region scope.

**Request Data Points**

- `destination_scope_id`
- `effective_date`
- `reason`

**Response Data Points**

- `transfer_id`
- `source_scope`, `destination_scope`
- `status`

**Estimated Payload**

- Request body: ~270 B
- Response body: ~920 B
- On-wire total: request ~1,420 B, response ~1,200 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant T as Transfer Service
    participant D as Members DB
    participant A as Audit Log
    C->>G: POST /v1/members/{id}/transfer
    G->>T: Validate transfer authority
    T->>D: Update member tenant assignment
    D-->>T: Transfer persisted
    T->>A: Log TRANSFER member
    T-->>G: Transfer summary
    G-->>C: 200 Transfer completed
```

---

## 4.4 Visitor APIs

### 13) POST `/visitors`

**Purpose:** Register a visitor interaction.

**Request Data Points**

- `name`, `gender`, `origin_altar`, `phone`
- `marital_status`
- `reason_for_visit` (optional)

**Response Data Points**

- `visitor_id`
- persisted visitor profile
- timestamps

**Estimated Payload**

- Request body: ~390 B
- Response body: ~1,000 B
- On-wire total: request ~1,540 B, response ~1,280 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant V as Visitor Service
    participant D as Visitors DB
    participant A as Audit Log
    C->>G: POST /v1/visitors
    G->>V: Validate scope + payload
    V->>D: Insert visitor record
    D-->>V: New visitor id
    V->>A: Log CREATE visitor
    V-->>G: Visitor created
    G-->>C: 201 Visitor record
```

### 14) GET `/visitors`

**Purpose:** List visitors with filters.

**Request Data Points**

- Query params: `page`, `page_size`, `search`, `origin_altar`

**Response Data Points**

- paged visitor summaries
- pagination metadata

**Estimated Payload**

- Request body: ~0 B
- Response body: ~5,420 B (20 records)
- On-wire total: request ~1,280 B, response ~5,700 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant V as Visitor Service
    participant D as Visitors DB
    C->>G: GET /v1/visitors?page=1&page_size=20
    G->>V: Apply scoped filtering
    V->>D: Query visitors by tenant
    D-->>V: Visitor page
    V-->>G: List payload
    G-->>C: 200 Visitors page
```

### 15) PATCH `/visitors/{id}`

**Purpose:** Update visitor record details.

**Request Data Points**

- Updatable fields: `origin_altar`, `phone`, `reason_for_visit`, `notes`

**Response Data Points**

- updated visitor entity

**Estimated Payload**

- Request body: ~230 B
- Response body: ~980 B
- On-wire total: request ~1,380 B, response ~1,260 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant V as Visitor Service
    participant D as Visitors DB
    participant A as Audit Log
    C->>G: PATCH /v1/visitors/{visitor_id}
    G->>V: Validate update permissions
    V->>D: Apply update
    D-->>V: Updated visitor
    V->>A: Log UPDATE visitor
    V-->>G: Updated payload
    G-->>C: 200 Visitor updated
```

### 16) POST `/visitors/{id}/convert-to-member`

**Purpose:** Convert visitor into member profile with consent.

**Request Data Points**

- `consent_status`
- `consent_form_id`
- `residence`
- `conversion_note`

**Response Data Points**

- `visitor_id`
- `member_id`
- `conversion_timestamp`

**Estimated Payload**

- Request body: ~310 B
- Response body: ~1,240 B
- On-wire total: request ~1,460 B, response ~1,520 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant X as Conversion Service
    participant VD as Visitors DB
    participant MD as Members DB
    C->>G: POST /v1/visitors/{id}/convert-to-member
    G->>X: Validate consent and scope
    X->>VD: Mark visitor converted
    X->>MD: Create member record
    MD-->>X: New member_id
    X-->>G: Conversion result
    G-->>C: 201 Conversion complete
```

---

## 4.5 Attendance and Revival Reporting APIs

### 17) POST `/attendance/entries`

**Purpose:** Capture service attendance for a date/service session.

**Request Data Points**

- `service_date`
- `service_type`
- `total_attendance`
- `male_count`
- `female_count`
- `children_count`

**Response Data Points**

- `attendance_entry_id`
- saved counts + timestamps

**Estimated Payload**

- Request body: ~270 B
- Response body: ~820 B
- On-wire total: request ~1,420 B, response ~1,100 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant R as Reporting Service
    participant D as Reports DB
    participant A as Audit Log
    C->>G: POST /v1/attendance/entries
    G->>R: Validate counts + context
    R->>D: Insert attendance entry
    D-->>R: Entry id
    R->>A: Log CREATE attendance
    R-->>G: Entry payload
    G-->>C: 201 Attendance saved
```

### 18) POST `/reports/revival`

**Purpose:** Create or draft a revival activity report.

**Request Data Points**

- `report_date`
- `activities[]`
- `attendance_count`
- `new_members_count`
- `visitor_count`
- `milestones` (text)
- `prayer_items` (optional)

**Response Data Points**

- `report_id`
- `status` (`draft`)
- normalized report summary

**Estimated Payload**

- Request body: ~830 B
- Response body: ~1,240 B
- On-wire total: request ~1,980 B, response ~1,520 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant R as Reporting Service
    participant D as Reports DB
    participant A as Audit Log
    C->>G: POST /v1/reports/revival
    G->>R: Validate schema + scoped rights
    R->>D: Insert draft report
    D-->>R: Report id + status
    R->>A: Log CREATE report
    R-->>G: Draft summary
    G-->>C: 201 Draft report
```

### 19) GET `/reports`

**Purpose:** List reports in scope by status/date.

**Request Data Points**

- Query: `status`, `from_date`, `to_date`, `page`, `page_size`

**Response Data Points**

- `items[]` report cards
- pagination
- aggregates (`draft_count`, `submitted_count`)

**Estimated Payload**

- Request body: ~0 B
- Response body: ~4,620 B (20 records)
- On-wire total: request ~1,300 B, response ~4,900 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant R as Reporting Service
    participant D as Reports DB
    C->>G: GET /v1/reports?status=submitted
    G->>R: Apply ABAC + tenant filters
    R->>D: Query report index
    D-->>R: Paged reports
    R-->>G: Reports list
    G-->>C: 200 Reports page
```

### 20) POST `/reports/{id}/submit`

**Purpose:** Move report from draft to submitted.

**Request Data Points**

- `submission_note` (optional)

**Response Data Points**

- `report_id`
- `status` (`submitted`)
- `submitted_at`, `submitted_by`

**Estimated Payload**

- Request body: ~110 B
- Response body: ~780 B
- On-wire total: request ~1,260 B, response ~1,060 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant R as Workflow Service
    participant D as Reports DB
    participant N as Notification Service
    C->>G: POST /v1/reports/{id}/submit
    G->>R: Validate transition draft->submitted
    R->>D: Update status
    D-->>R: Updated report
    R->>N: Notify regional reviewers
    R-->>G: Submission state
    G-->>C: 200 Submitted
```

### 21) POST `/reports/{id}/approve`

**Purpose:** Approve a submitted report at regional/global level.

**Request Data Points**

- `approval_level` (`regional` | `global`)
- `approval_note`

**Response Data Points**

- `report_id`
- `status` (`approved`)
- `approved_by`, `approved_at`

**Estimated Payload**

- Request body: ~130 B
- Response body: ~860 B
- On-wire total: request ~1,280 B, response ~1,140 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant R as Workflow Service
    participant P as Policy Engine
    participant D as Reports DB
    C->>G: POST /v1/reports/{id}/approve
    G->>R: Request approval transition
    R->>P: Verify admin level + scope
    P-->>R: Authorized
    R->>D: Set approved state
    D-->>R: Updated report
    R-->>G: Approval result
    G-->>C: 200 Approved
```

### 22) POST `/reports/{id}/export-pdf`

**Purpose:** Trigger asynchronous PDF export via queue workers.

**Request Data Points**

- `template` (string)
- `include_signoff` (boolean)

**Response Data Points**

- `job_id`
- `status` (`queued`)
- `eta_seconds`

**Estimated Payload**

- Request body: ~150 B
- Response body: ~700 B
- On-wire total: request ~1,300 B, response ~980 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant R as Reporting API
    participant Q as Redis Queue
    participant W as Celery Worker
    C->>G: POST /v1/reports/{id}/export-pdf
    G->>R: Validate request + scope
    R->>Q: Enqueue PDF job
    Q-->>R: job_id
    R-->>G: Job accepted
    G-->>C: 202 Queued
    Q->>W: Execute PDF generation async
```

### 23) GET `/jobs/{id}`

**Purpose:** Check async job status and download artifact URL when ready.

**Request Data Points**

- Path: `job_id`

**Response Data Points**

- `job_id`
- `status` (`queued|running|succeeded|failed`)
- `progress_percent`
- `artifact_url` (nullable)

**Estimated Payload**

- Request body: ~0 B
- Response body: ~1,040 B
- On-wire total: request ~1,220 B, response ~1,320 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant J as Job Service
    participant S as Job Store
    C->>G: GET /v1/jobs/{job_id}
    G->>J: Resolve job status
    J->>S: Read latest state
    S-->>J: Status + artifact
    J-->>G: Job payload
    G-->>C: 200 Job status
```

---

## 4.6 Analytics and Compliance APIs

### 24) GET `/analytics/conversion-rate`

**Purpose:** Visitor-to-member conversion analytics.

**Request Data Points**

- Query: `from_date`, `to_date`, `group_by` (`week|month`)

**Response Data Points**

- `series[]` with period buckets
- `visitors_total`
- `members_converted_total`
- `conversion_rate_percent`

**Estimated Payload**

- Request body: ~0 B
- Response body: ~2,170 B
- On-wire total: request ~1,240 B, response ~2,450 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant A as Analytics Service
    participant D as Warehouse/DB
    C->>G: GET /v1/analytics/conversion-rate
    G->>A: Forward scoped query
    A->>D: Aggregate visitor/member metrics
    D-->>A: Time series data
    A-->>G: Computed conversion rate
    G-->>C: 200 Analytics payload
```

### 25) GET `/analytics/growth-trends`

**Purpose:** Membership and activity trend analytics.

**Request Data Points**

- Query: `from_date`, `to_date`, `metric`, `granularity`

**Response Data Points**

- `series[]` growth points
- `trend_direction`
- `delta_percent`

**Estimated Payload**

- Request body: ~0 B
- Response body: ~2,620 B
- On-wire total: request ~1,260 B, response ~2,900 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant A as Analytics Service
    participant D as Warehouse/DB
    C->>G: GET /v1/analytics/growth-trends
    G->>A: Validate metric + scope
    A->>D: Build trend aggregation
    D-->>A: Aggregated points
    A-->>G: Trend response
    G-->>C: 200 Growth trends
```

### 26) GET `/audit-logs`

**Purpose:** Compliance-grade action trail query.

**Request Data Points**

- Query: `action`, `actor_id`, `entity`, `from_date`, `to_date`, paging

**Response Data Points**

- `items[]` each with:
  - `log_id`, `action`, `occurred_at`
  - `user_id`, `target_entity`, `target_id`, `tenant_id`

**Estimated Payload**

- Request body: ~0 B
- Response body: ~4,020 B (25 records)
- On-wire total: request ~1,300 B, response ~4,300 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant Cmp as Compliance API
    participant L as Audit Log Store
    C->>G: GET /v1/audit-logs
    G->>Cmp: Validate high-privilege access
    Cmp->>L: Filter by action/date/scope
    L-->>Cmp: Log events page
    Cmp-->>G: Audit response
    G-->>C: 200 Audit logs
```

---

## 4.7 Security and Operations APIs

### 27) GET `/anomalies`

**Purpose:** Retrieve flagged behavioral anomalies.

**Request Data Points**

- Query: `status`, `severity`, `from_date`, paging

**Response Data Points**

- `items[]` with user, anomaly score, trigger reason, timestamp

**Estimated Payload**

- Request body: ~0 B
- Response body: ~3,320 B
- On-wire total: request ~1,220 B, response ~3,600 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant X as Anomaly API
    participant M as ML Engine
    participant D as Security DB
    C->>G: GET /v1/anomalies
    G->>X: Request anomaly list
    X->>D: Query stored anomaly events
    X->>M: Enrich scores if needed
    M-->>X: Scored anomalies
    X-->>G: Anomaly page
    G-->>C: 200 Anomalies
```

### 28) POST `/accounts/{user_id}/freeze`

**Purpose:** Freeze account access after anomaly or compliance event.

**Request Data Points**

- `reason`
- `reference_case_id`
- `freeze_until` (optional)

**Response Data Points**

- `user_id`
- `status` (`frozen`)
- `effective_at`

**Estimated Payload**

- Request body: ~110 B
- Response body: ~700 B
- On-wire total: request ~1,260 B, response ~980 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant S as Security Service
    participant D as User Store
    participant A as Audit Log
    C->>G: POST /v1/accounts/{user_id}/freeze
    G->>S: Validate Super User authority
    S->>D: Set account status=frozen
    D-->>S: Updated account
    S->>A: Log FREEZE action
    S-->>G: Freeze result
    G-->>C: 200 Account frozen
```

### 29) POST `/accounts/{user_id}/unfreeze`

**Purpose:** Restore account access after review.

**Request Data Points**

- `resolution_note`

**Response Data Points**

- `user_id`
- `status` (`active`)
- `unfrozen_at`

**Estimated Payload**

- Request body: ~110 B
- Response body: ~700 B
- On-wire total: request ~1,260 B, response ~980 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant S as Security Service
    participant D as User Store
    participant A as Audit Log
    C->>G: POST /v1/accounts/{user_id}/unfreeze
    G->>S: Validate Super User authority
    S->>D: Set account status=active
    D-->>S: Updated account
    S->>A: Log UNFREEZE action
    S-->>G: Unfreeze result
    G-->>C: 200 Account active
```

### 30) GET `/monitoring/health`

**Purpose:** Provide system health indicators for operations dashboard.

**Request Data Points**

- Optional query: `include_workers=true`

**Response Data Points**

- `api_status`
- `db_status`
- `redis_status`
- `celery_workers[]`
- `queue_depth`
- `error_rate_5m`

**Estimated Payload**

- Request body: ~0 B
- Response body: ~1,370 B
- On-wire total: request ~1,180 B, response ~1,650 B

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant O as Ops API
    participant DB as DB Monitor
    participant Q as Queue Monitor
    participant W as Worker Sentinel
    C->>G: GET /v1/monitoring/health
    G->>O: Request health snapshot
    O->>DB: Probe DB
    O->>Q: Probe queue depth
    O->>W: Probe worker states
    O-->>G: Consolidated health
    G-->>C: 200 Health snapshot
```



## 6) Error Codes


Standard codes:

- `400` validation error
- `401` unauthenticated / invalid token
- `403` scope/role forbidden
- `404` not found (within visible tenant scope)
- `409` state conflict (invalid workflow transition)
- `422` semantic validation failure
- `429` rate limit exceeded
- `500` unexpected server failure

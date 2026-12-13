# ADR-0004: SPF Request Service — Idempotent Request Creation and Compare-and-Swap State Transitions

## Status

Proposed (Group 6: Requests — Feature 30, Request creation + CAS). Applies to the `requests` service and to every feature that changes the state of an SPF request (Features 31, 33, 34 and 35).

This document is both the architecture decision and the implementation specification of the service.

---

## Context

An SPF request dispatches a collection truck to a specific waste location. Its lifecycle has six states — `REQUESTED → ASSIGNED → IN_PROGRESS → COLLECTED`, plus the terminal states `REJECTED` and `CANCELLED` — and every change must appear in an audit trail. Each state change has a direct financial and operational cost, so the service must withstand:

* **Duplicate creation:** a field agent on an unstable mobile network submits a request, the response is lost, and the client retries.
* **Double dispatch:** two operators click "Assign" on the same request within the same second.
* **Lost updates:** operator A assigns a request while operator B cancels it, and the second write silently overwrites the first.
* **Invalid transitions:** a stale client tries to move a request from `COLLECTED` back to `ASSIGNED`, or skips `IN_PROGRESS`.
* **Cross-tenant access:** an operator from one district tries to read or change another district's request.
* **Lost notifications:** a state change commits but the dashboard or the SPF is never told.

DWMS favours availability for the map, telemetry and notifications, where a few seconds of staleness is invisible. SPF request writes are the exception: an incorrect answer (two trucks, a lost assignment) is worse than no answer, so this service chooses consistency over availability.

---

## Decision

We will build the `requests` service around five rules:

1. **Idempotent creation:** `POST /api/v1/requests` accepts an optional `X-Idempotency-Key`; a retry with the same key and body receives the stored original response.
2. **One active request per waste location:** at most one request per `(tenant_id, location_id)` may be `REQUESTED`, `ASSIGNED` or `IN_PROGRESS`, enforced by a partial unique index.
3. **Compare-and-swap (CAS) on every transition:** each request has a `version`; a transition is a single conditional `UPDATE … WHERE id, tenant_id, state, version`, and the client sends the version it last read in `If-Match`.
4. **One transaction per change, with a transactional outbox:** the state change, its audit row and its event are written in the same database transaction; a relay publishes the event to Redis afterwards.
5. **Zero-trust identity:** the service verifies the JWT itself (ADR-0001); the token is the only source of truth for `tenant_id`, `sub` and `role`. The gateway also sends `X-Tenant-Id`, which the service only compares with the token: a mismatch is rejected.

---

## Service Overview

The SPF Request Service owns the **SPF request**: the formal, timestamped dispatch of the waste-collection service provider (SPF) to one waste location. It is the single source of truth for a request's state, version and history.

| In scope | Out of scope (owner) |
|---|---|
| Creating, reading and listing requests | Waste locations and fill levels (`locations`) |
| The state machine and the CAS mechanism | Tokens, users, roles (Auth, in the gateway — ADR-0001) |
| Audit rows for every state change | Provider selection and capacity (Features 31, 49) |
| Publishing request events (outbox + relay) | Webhook dispatch to the SPF (Feature 32) |
| Cleaning up idempotency keys and published events | Delivering events to browsers (`realtime`) and by email/SMS (`notifications`); SLA breaches (Feature 35) |

### Roles

Roles come from the `role` claim of the verified token.

| Role | Create | Read | Rationale |
|---|---|---|---|
| `citizen` | No | No | Citizens report waste; dispatching the SPF is an operator decision. |
| `field_agent` | Yes | Own tenant | Requests collection for a location they inspected. |
| `supervisor` | Yes | Own tenant | Main dashboard operator. |
| `admin` | Yes, own tenant | Any tenant | Same as supervisor; may also read and list other tenants' requests. |

Permissions for each transition are defined by the feature that owns it.

**Admin scope.** Cross-tenant access is allowed only for `admin`, and only for **reads**, through one explicit check in code, never because a tenant value is missing. An `admin` reads any request by id and lists another tenant's requests with the `tenant_id` query parameter. Every **write** (create and all transitions) is limited to the admin's own tenant, like any other caller: SPF dispatch is the district's decision, and every CAS `UPDATE` stays scoped by the caller's tenant.

### Lifecycle

| From | To | Action | Guard | Owner |
|---|---|---|---|---|
| — | `REQUESTED` | create | Location exists in the tenant; no active request for it | 30 |
| `REQUESTED` | `ASSIGNED` | `assign` | `provider_id` set; provider has capacity | 31 |
| `REQUESTED` | `REJECTED` | `reject` | `reason` required | 34 |
| `REQUESTED` | `CANCELLED` | `cancel` | Caller is the creator (`requested_by`) | 34 |
| `ASSIGNED` | `IN_PROGRESS` | `start` | Acknowledged by the SPF worker | 33 |
| `ASSIGNED` | `REJECTED` | `reject` | SPF unavailable; `reason` required | 34 |
| `ASSIGNED` | `CANCELLED` | `cancel` | Caller is the creator | 34 |
| `IN_PROGRESS` | `COLLECTED` | `collect` | Location fill level reset to empty | 33 |
| `IN_PROGRESS` | `CANCELLED` | `cancel` | Emergency only; `reason` required | 34 |

`COLLECTED`, `REJECTED` and `CANCELLED` are terminal. There are no backward transitions.

```mermaid
stateDiagram-v2
    [*] --> REQUESTED : create
    REQUESTED --> ASSIGNED : assign
    REQUESTED --> REJECTED : reject
    REQUESTED --> CANCELLED : cancel
    ASSIGNED --> IN_PROGRESS : start
    ASSIGNED --> REJECTED : reject
    ASSIGNED --> CANCELLED : cancel
    IN_PROGRESS --> COLLECTED : collect
    IN_PROGRESS --> CANCELLED : cancel (emergency)
    COLLECTED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
```

---

## System Architecture

```mermaid
flowchart LR
    DASH["Operations dashboard"] -->|HTTPS + Bearer JWT| GW
    FA["Field-agent app"] -->|HTTPS + Bearer JWT| GW

    GW["API Gateway<br/>auth · JWKS · rate limit · routing"]

    subgraph REQ ["requests service (N stateless replicas)"]
        API["HTTP API<br/>JWT check · CAS · idempotency"]
        JOB["Background jobs<br/>outbox relay · cleanup"]
    end

    DB[("PostgreSQL 16<br/>schema: requests")]
    LOC["locations service"]
    BUS[("Redis Pub/Sub<br/>dwms.requests.events")]

    GW -->|HTTP, Authorization forwarded| API
    API -.->|JWKS, cached 1 h| GW
    API -->|one transaction per change| DB
    API -->|"GET /api/v1/locations/{id}"| LOC
    JOB -->|poll outbox · cleanup| DB
    JOB -->|PUBLISH| BUS
    BUS --> RT["realtime"]
    BUS --> NTF["notifications"]
```

* The gateway authenticates and rate-limits, removes any client-sent `X-Tenant-Id` and `X-User-Id`, sets them from the verified token, and forwards them with the original `Authorization` header and an `X-Request-Id`.
* Every replica serves every request and runs the background jobs; all coordination happens in PostgreSQL.
* The service reads only its own `requests` schema. Locations are checked through the Locations HTTP API.
* HTTP handlers never call Redis; only the outbox relay does.

### Technology

| Concern | Choice |
|---|---|
| Runtime | Python 3.11+, FastAPI, Pydantic v2 |
| Database | PostgreSQL 16 (PostGIS image); SQLAlchemy 2 async with `asyncpg`; Alembic migrations |
| Outbound HTTP | `httpx` (async) |
| JWT | `PyJWT[crypto]`, RS256 only |
| Messaging | Redis 7 Pub/Sub |

### Configuration

| Variable | Default / example | Purpose |
|---|---|---|
| `REQUESTS_DATABASE_URL` | `postgresql+asyncpg://dwms:…@postgres:5432/dwms` | Database connection |
| `REQUESTS_DB_SCHEMA` | `requests` | Schema owned by this service |
| `LOCATIONS_SERVICE_URL` | `http://locations:8001` | Locations API |
| `LOCATIONS_TIMEOUT_SECONDS` | `2` | Location check timeout |
| `REDIS_URL` | `redis://redis:6379/0` | Event delivery |
| `REQUESTS_EVENTS_CHANNEL` | `dwms.requests.events` | Pub/Sub channel |
| `AUTH_JWKS_URL` | `http://gateway:8080/.well-known/jwks.json` | Token verification keys |
| `AUTH_PUBLIC_KEY` | PEM | Development/test fallback for the JWKS (ADR-0001) |
| `JWT_ISSUER` / `JWT_AUDIENCE` | `dwms-auth-service` / `dwms-microservices` | Required `iss` / `aud` |
| `IDEMPOTENCY_KEY_TTL_HOURS` | `24` | Key retention |
| `IDEMPOTENCY_LOCK_SECONDS` | `30` | How long an in-progress key blocks a concurrent call |
| `OUTBOX_POLL_INTERVAL_MS` | `500` | Relay polling interval |
| `OUTBOX_BATCH_SIZE` | `100` | Events claimed per poll |
| `OUTBOX_BATCH_MAX_SECONDS` | `5` | Longest time one batch may hold its row locks |
| `OUTBOX_RETENTION_DAYS` | `7` | Retention of published events |
| `LOG_LEVEL` | `info` | Logging |

The service listens on port **8003**.

---

## API Specification

### Conventions

* **Base path:** `/api/v1/requests`, reached through the gateway.
* **Authentication:** `Authorization: Bearer <token>` on every endpoint except `/healthz` (see [Authentication](#authentication)).
* **Bodies:** `application/json; charset=utf-8`. Unknown fields are rejected.
* **Types:** request and location ids are UUIDs (a malformed `request_id` in the path → `422 validation_error`); `tenant_id` and `sub` are strings; timestamps are ISO 8601 UTC (`2026-12-09T10:15:30Z`).
* **Versions:** every request representation carries `version`, also returned as a strong `ETag` (`ETag: "3"`).
* **Correlation:** `X-Request-Id` from the gateway (or a generated ULID) is logged and returned as `request_id` in errors.
* **Rate limiting:** done by the gateway (`429` with `Retry-After`).

### Error envelope

```json
{
  "code": "request_state_conflict",
  "message": "Request 5b1f0c2e-8a4d-4c55-9d43-2f0e7d6b1a90 was changed by someone else. It is now ASSIGNED.",
  "request_id": "01HVXL7Q2M3N4P5R6S7T8V9W0X",
  "current": { "state": "ASSIGNED", "version": 2 }
}
```

| Field | Required | Description |
|---|---|---|
| `code` | yes | `validation_error`, `unauthorized`, `forbidden`, `location_not_found`, `request_not_found`, `active_request_exists`, `idempotency_in_progress`, `idempotency_key_reused`, `precondition_required`, `request_state_conflict`, `invalid_transition`, `locations_unavailable`, `service_unavailable`, `tenant_mismatch`, `tenant_forbidden` or `tenant_suspended`. Codes are lower snake_case, the convention shared with the tenant guard. |
| `message` | yes | Human-readable explanation |
| `request_id` | yes | Correlation id |
| `existing_request_id` | with `active_request_exists` | Id of the active request for the location |
| `current` | with `request_state_conflict` | `{ "state", "version" }` of the request now |

Every authenticated endpoint can also return `401 unauthorized` (token missing, expired or invalid), `403 forbidden` (role not allowed), `403 tenant_mismatch` / `tenant_forbidden` / `tenant_suspended` (see [Authentication](#authentication)) and `503 service_unavailable` (the database is unreachable; nothing was changed, retry with backoff).

### `SpfRequest` representation

```json
{
  "id": "5b1f0c2e-8a4d-4c55-9d43-2f0e7d6b1a90",
  "tenant_id": "district-douala-01",
  "location_id": "7f3a2c1e-4b5d-4e6f-8a9b-0c1d2e3f4a5b",
  "state": "REQUESTED",
  "priority": "HIGH",
  "notes": "Overflowing bins at the market entrance.",
  "requested_by": "550e8400-e29b-41d4-a716-446655440000",
  "version": 1,
  "created_at": "2026-12-09T10:15:30Z",
  "updated_at": "2026-12-09T10:15:30Z"
}
```

`notes` may be `null`; `requested_by` is the creator's `sub`. Features 31 and 34 add `provider_id` and `reason` when they introduce those transitions.

### `POST /api/v1/requests` — create a request

| Header | Required | Description |
|---|---|---|
| `X-Idempotency-Key` | no (recommended) | Opaque string of 16–64 characters (a ULID or UUID is recommended); scoped to `(tenant_id, sub)`; kept 24 h |

| Body field | Type | Required | Rules |
|---|---|---|---|
| `location_id` | uuid | yes | Must exist in the caller's tenant |
| `priority` | string | no | `LOW`, `NORMAL` (default) or `HIGH` |
| `notes` | string | no | At most 1000 characters |

```http
POST /api/v1/requests HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
X-Idempotency-Key: 01HVXL7Q2M3N4P5R6S7T8V9W0X
Content-Type: application/json

{ "location_id": "7f3a2c1e-4b5d-4e6f-8a9b-0c1d2e3f4a5b", "priority": "HIGH", "notes": "Overflowing bins at the market entrance." }
```

```http
HTTP/1.1 201 Created
Location: /api/v1/requests/5b1f0c2e-8a4d-4c55-9d43-2f0e7d6b1a90
ETag: "1"
Content-Type: application/json

{ …SpfRequest with state "REQUESTED" and version 1… }
```

| Status | Code | When |
|---|---|---|
| `201` | — | Created, in state `REQUESTED` with version 1 |
| `404` | `location_not_found` | The location does not exist in the caller's tenant |
| `409` | `active_request_exists` | The location already has an active request (also what a keyless retry receives) |
| `409` | `idempotency_in_progress` | A call with the same key is still running; retry shortly |
| `422` | `validation_error` | Invalid body or malformed key |
| `422` | `idempotency_key_reused` | Same key, different body |
| `503` | `locations_unavailable` | Locations unreachable; nothing was stored |

A retry with the same key and body receives the stored `201`, `404` or `409 active_request_exists` response unchanged.

### `GET /api/v1/requests/{request_id}` — read a request

| Status | Code | When |
|---|---|---|
| `200` | — | `SpfRequest`, with `ETag: "<version>"` |
| `404` | `request_not_found` | No such request in the caller's tenant (any tenant, for `admin`). A request in another tenant also returns `404`, so its existence is never revealed. |

### `GET /api/v1/requests` — list requests

Returns the caller's tenant's requests that match every given filter, one page at a time. It serves the dashboard's SPF queue (Feature 41) and lets clients catch up on changes they missed. Roles: as for reading a request.

| Query parameter | Type | Rules |
|---|---|---|
| `state` | string, repeatable | Only these states, e.g. `?state=REQUESTED&state=ASSIGNED` |
| `location_id` | uuid | Only requests for this waste location |
| `tenant_id` | string | `admin` only: list this tenant's requests (default: own tenant). Any other role naming a tenant other than its own → `403 tenant_forbidden` |
| `updated_since` | date-time | Only requests created or changed strictly after this instant; switches to change-feed order |
| `limit` | integer | 1–500, default 100 |
| `cursor` | string | Opaque `next_cursor` from the previous page; valid only with the filters it was issued for |

**Two orders:**

* **Queue order** (default): `created_at` ascending, then `id`, so the longest-waiting request comes first.
* **Change-feed order** (with `updated_since`): `updated_at` ascending, then `id`, so a client can follow every change in order.

Paging is by position (keyset), not by offset, so a request that changes between two pages never causes another to be skipped or repeated. In change-feed order, a request that changes while the client pages appears again on a later page; the client keeps the copy with the higher `version`. Each item's `version` is its `ETag`, to be sent as `If-Match` on a transition.

```http
GET /api/v1/requests?state=REQUESTED&limit=2 HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

```json
{
  "items": [
    { "id": "0c7e5d2a-1f3b-4a6c-8d9e-2b4f6a8c0e1d", "state": "REQUESTED", "created_at": "2026-12-13T08:00:00Z", "…": "other SpfRequest fields" },
    { "id": "5b1f0c2e-8a4d-4c55-9d43-2f0e7d6b1a90", "state": "REQUESTED", "created_at": "2026-12-13T08:05:00Z", "…": "other SpfRequest fields" }
  ],
  "next_cursor": "<opaque string>"
}
```

`next_cursor` marks the position after the **last item returned** (here the second); the next page starts strictly after it. It is `null` on the last page. Clients must treat it as opaque: never parse, build or modify it.

| Status | Code | When |
|---|---|---|
| `200` | — | One page: `{ "items": [SpfRequest], "next_cursor": string or null }` |
| `422` | `validation_error` | Unknown `state`, malformed `location_id` or `updated_since`, `limit` out of range, or a `cursor` that is malformed or was issued for other filters |

**Loading a list and following live events:** subscribe to the realtime channel first and buffer its events, then load the list, then apply the buffered events, ignoring any whose `version` is not higher than the row's. Subscribing after loading loses the changes made in between.

### Transition endpoints (Features 31, 33, 34)

Each transition is added by the feature that owns it and must follow this contract:

* **Path:** `POST /api/v1/requests/{request_id}/{action}`, where `action` is from the [lifecycle table](#lifecycle).
* **Body:** `assign` → `{ "provider_id": "<uuid>" }`; `reject` → `{ "reason": "<text>" }`; `cancel` → `{ "reason": "<text>" }` (`reason` required from `IN_PROGRESS`); `start` and `collect` → `{}`.
* **Header:** `If-Match: "<version>"`, the `ETag` from the caller's last read.

| Status | Code | When |
|---|---|---|
| `200` | — | Applied; `SpfRequest` with `ETag: "<new version>"` |
| `404` | `request_not_found` | No such request in the caller's tenant |
| `409` | `invalid_transition` | `If-Match` is current, but the action is not allowed from the current state |
| `409` | `request_state_conflict` | `If-Match` is stale (checked before the action); body includes `current` |
| `422` | `validation_error` | Invalid body, or `If-Match` is not one strong ETag (`W/"1"`, `*`, lists) |
| `428` | `precondition_required` | `If-Match` missing |

On `409 request_state_conflict` the client re-reads and lets the user decide again; it never retries automatically. This also applies when a client retries a transition whose response was lost: it cannot tell its own earlier success from another operator's change, so it shows the current state instead of assuming either.

### `GET /healthz`

No authentication. `200 {"status": "ok"}` while the process is running.

---

## Data Model

All tables live in the schema `requests`, which only this service reads or writes. `location_id`, `provider_id`, `requested_by` and `actor_id` point to data owned by other services and have **no foreign keys**; services never join across schemas.

```mermaid
erDiagram
    SPF_REQUESTS ||--o{ SPF_REQUEST_TRANSITIONS : "audit trail"
    SPF_REQUESTS ||--o{ OUTBOX_EVENTS : "events"
    SPF_REQUESTS |o--o{ IDEMPOTENCY_KEYS : "created by"

    SPF_REQUESTS {
        uuid id PK
        text tenant_id
        uuid location_id
        text state
        int version
    }
    SPF_REQUEST_TRANSITIONS {
        bigint id PK
        uuid request_id FK
        int version
    }
    OUTBOX_EVENTS {
        bigint id PK
        uuid event_id UK
        uuid request_id FK
        int version
        timestamptz published_at
    }
    IDEMPOTENCY_KEYS {
        text tenant_id PK
        text user_id PK
        text key PK
        uuid request_id FK
    }
```

The Alembic migrations, applied in order, must produce exactly this schema:

```sql
CREATE SCHEMA IF NOT EXISTS requests;

-- One row per SPF request.
CREATE TABLE requests.spf_requests (
    id            uuid        PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id     text        NOT NULL,                       -- from the token
    location_id   uuid        NOT NULL,                       -- owned by the locations service
    state         text        NOT NULL DEFAULT 'REQUESTED'
                  CHECK (state IN ('REQUESTED','ASSIGNED','IN_PROGRESS','COLLECTED','REJECTED','CANCELLED')),
    priority      text        NOT NULL DEFAULT 'NORMAL' CHECK (priority IN ('LOW','NORMAL','HIGH')),
    notes         text        CHECK (char_length(notes) <= 1000),
    requested_by  text        NOT NULL,                       -- creator's sub
    provider_id   uuid,                                       -- set by Feature 31
    reason        text,                                       -- set by Feature 34
    version       integer     NOT NULL DEFAULT 1 CHECK (version >= 1),  -- CAS version
    created_at    timestamptz NOT NULL DEFAULT now(),
    updated_at    timestamptz NOT NULL DEFAULT now()
);

-- Rule 2: at most one active request per location within a tenant.
CREATE UNIQUE INDEX spf_requests_one_active_per_location
    ON requests.spf_requests (tenant_id, location_id)
    WHERE state IN ('REQUESTED','ASSIGNED','IN_PROGRESS');

-- List, queue order: a tenant's requests by state, oldest first (keyset on created_at, id).
CREATE INDEX spf_requests_tenant_state_created
    ON requests.spf_requests (tenant_id, state, created_at, id);

-- List, change-feed order: a tenant's requests by last change (keyset on updated_at, id).
CREATE INDEX spf_requests_tenant_updated
    ON requests.spf_requests (tenant_id, updated_at, id);

-- Audit trail: one insert-only row per state change, including creation.
CREATE TABLE requests.spf_request_transitions (
    id              bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    request_id      uuid        NOT NULL REFERENCES requests.spf_requests (id) ON DELETE RESTRICT,
    tenant_id       text        NOT NULL,
    from_state      text        CHECK (from_state IN ('REQUESTED','ASSIGNED','IN_PROGRESS','COLLECTED','REJECTED','CANCELLED')),  -- NULL for creation
    to_state        text        NOT NULL CHECK (to_state IN ('REQUESTED','ASSIGNED','IN_PROGRESS','COLLECTED','REJECTED','CANCELLED')),
    version         integer     NOT NULL CHECK (version >= 1),  -- request version after the change
    actor_id        text        NOT NULL,                     -- caller's sub
    correlation_id  text        NOT NULL,                     -- X-Request-Id
    reason          text,
    occurred_at     timestamptz NOT NULL DEFAULT now(),
    UNIQUE (request_id, version)
);

-- Events waiting to be (or already) published by the outbox relay.
CREATE TABLE requests.outbox_events (
    id            bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,  -- publishing order
    event_id      uuid        NOT NULL UNIQUE,                -- same value as payload.event_id
    type          text        NOT NULL CHECK (type IN ('request.created','request.state_changed')),
    tenant_id     text        NOT NULL,
    request_id    uuid        NOT NULL REFERENCES requests.spf_requests (id) ON DELETE RESTRICT,
    version       integer     NOT NULL CHECK (version >= 1),
    payload       jsonb       NOT NULL,                       -- the event exactly as published
    created_at    timestamptz NOT NULL DEFAULT now(),
    available_at  timestamptz NOT NULL DEFAULT now(),         -- next attempt not before
    published_at  timestamptz,                                -- NULL until Redis accepted it
    attempts      integer     NOT NULL DEFAULT 0,
    last_error    text,
    UNIQUE (request_id, version)
);

CREATE INDEX outbox_events_unpublished
    ON requests.outbox_events (available_at, id)
    WHERE published_at IS NULL;

-- Stored outcomes of creates sent with X-Idempotency-Key.
CREATE TABLE requests.idempotency_keys (
    tenant_id         text        NOT NULL,
    user_id           text        NOT NULL,                   -- caller's sub
    key               text        NOT NULL CHECK (char_length(key) BETWEEN 16 AND 64),
    request_hash      char(64)    NOT NULL,                   -- SHA-256 hex of the canonical body
    status            text        NOT NULL CHECK (status IN ('IN_PROGRESS','COMPLETED')),
    locked_until      timestamptz,                            -- while IN_PROGRESS
    response_status   smallint,                               -- stored response, when COMPLETED
    response_headers  jsonb,
    response_body     jsonb,
    request_id        uuid        REFERENCES requests.spf_requests (id) ON DELETE SET NULL,
    created_at        timestamptz NOT NULL DEFAULT now(),
    expires_at        timestamptz NOT NULL,
    PRIMARY KEY (tenant_id, user_id, key)
);

CREATE INDEX idempotency_keys_expires_at ON requests.idempotency_keys (expires_at);
```

---

## Implementation Design

### Authentication

1. Missing `Authorization: Bearer` → `401`.
2. Verify the RS256 signature with the JWKS key matching the token's `kid` (JWKS cached 1 hour, refetched once on an unknown `kid`). Reject any other algorithm.
3. Check `iss`, `aud` and `exp` with 30 seconds of clock tolerance → `401` on failure.
4. Take `sub`, `role` and `tenant_id` from the verified claims. They are the only source of truth; nothing in the headers, query or body can set or override them.
5. **Cross-check `X-Tenant-Id`:** if the header is present and differs from the token's `tenant_id` → `403 tenant_mismatch`, and log a security event (the caller bypassed the gateway, or the gateway is faulty). A missing header is not an error.
6. **Check the tenant's status** in the tenant directory (Feature 15), through the shared tenant guard: unknown tenant → `403 tenant_forbidden`; suspended tenant → `403 tenant_suspended`.
7. Check the role against the [roles table](#roles) → `403 forbidden`.

### Create

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant RQ as requests service
    participant DB as PostgreSQL
    participant LOC as locations service

    C->>RQ: POST /api/v1/requests (X-Idempotency-Key)
    RQ->>RQ: authenticate, validate body
    RQ->>DB: reserve key
    alt key already COMPLETED with the same body
        RQ-->>C: stored response
    else key reserved
        RQ->>LOC: GET /api/v1/locations/{location_id}
        LOC-->>RQ: 200
        RQ->>DB: one transaction: request, audit row, outbox event, key completed
        RQ-->>C: 201 Created, Location, ETag "1"
    end
```

1. **Authenticate and validate** the body (`422 validation_error`; not stored under the key).
2. **Reserve the key**, if `X-Idempotency-Key` is present. `request_hash` is the SHA-256 of the validated body as JSON with sorted keys, no whitespace and defaults applied.

   ```sql
   INSERT INTO requests.idempotency_keys
       (tenant_id, user_id, key, request_hash, status, locked_until, expires_at)
   VALUES (:tenant_id, :sub, :key, :hash, 'IN_PROGRESS',
           now() + make_interval(secs => :lock_seconds),
           now() + make_interval(hours => :ttl_hours))
   ON CONFLICT (tenant_id, user_id, key) DO NOTHING
   RETURNING key;
   ```

   If no row is returned, read the existing key:
   * different `request_hash` → `422 idempotency_key_reused`;
   * `COMPLETED` → return the stored status, headers and body; stop;
   * `IN_PROGRESS` with `locked_until > now()` → `409 idempotency_in_progress`;
   * `IN_PROGRESS` with `locked_until <= now()` (earlier attempt crashed) → take it over with `UPDATE … SET locked_until = now() + :lock_seconds WHERE … AND locked_until <= now()`; 0 rows updated → `409 idempotency_in_progress`.
3. **Check the location:** `GET {LOCATIONS_SERVICE_URL}/api/v1/locations/{location_id}`, forwarding `Authorization` and `X-Request-Id`, with a `LOCATIONS_TIMEOUT_SECONDS` timeout.
   * `200` → continue;
   * `404` → outcome `404 location_not_found` (go to step 5);
   * timeout, connection error or `5xx` → delete the reserved key and return `503 locations_unavailable`.
4. **Write in one transaction:**

   ```sql
   INSERT INTO requests.spf_requests (tenant_id, location_id, priority, notes, requested_by)
   VALUES (:tenant_id, :location_id, :priority, :notes, :sub)
   RETURNING *;

   INSERT INTO requests.spf_request_transitions
       (request_id, tenant_id, from_state, to_state, version, actor_id, correlation_id)
   VALUES (:id, :tenant_id, NULL, 'REQUESTED', 1, :sub, :correlation_id);

   INSERT INTO requests.outbox_events (event_id, type, tenant_id, request_id, version, payload)
   VALUES (:event_id, 'request.created', :tenant_id, :id, 1, :event_payload);
   ```

   The service generates `event_id` and builds `event_payload` (see [Events](#events-and-the-outbox-relay)) before the insert; the payload's `event_id` must equal the column's.

   If the first insert violates `spf_requests_one_active_per_location`, roll back and use outcome `409 active_request_exists` with the id of the active request for `(tenant_id, location_id)`. If that request was closed in the meantime and none is found, retry the transaction once.
5. **Complete the key** for the outcomes `201`, `404 location_not_found` and `409 active_request_exists`. For `201` this runs inside the transaction of step 4, so the request and its stored response commit together.

   ```sql
   UPDATE requests.idempotency_keys
      SET status = 'COMPLETED', locked_until = NULL,
          response_status = :status, response_headers = :headers,
          response_body = :body, request_id = :request_id
    WHERE tenant_id = :tenant_id AND user_id = :sub AND key = :key;
   ```

6. **Respond** `201` with `Location`, `ETag: "1"` and the `SpfRequest`. The handler does not publish; the outbox relay does.

### Transition (CAS)

1. **Authenticate** and validate the body.
2. **Parse `If-Match`:** missing → `428 precondition_required`; not exactly one strong ETag `"<positive integer>"` → `422 validation_error`. The integer is `expected_version`.
3. **Read the row in the tenant:** `SELECT state, version FROM requests.spf_requests WHERE id = :id AND tenant_id = :tenant_id`, with the caller's own tenant even for `admin`. None → `404 request_not_found`. `version` differs from `expected_version` → `409 request_state_conflict` with `current` (a stale client learns that the request changed, not only that its action is now invalid).
4. **Check the transition** against the lifecycle table (`409 invalid_transition`) and the owning feature's guard.
5. **Write in one transaction:**

   ```sql
   UPDATE requests.spf_requests
      SET state       = :to_state,
          provider_id = COALESCE(:provider_id, provider_id),
          reason      = COALESCE(:reason, reason),
          version     = version + 1,
          updated_at  = now()
    WHERE id        = :request_id
      AND tenant_id = :tenant_id
      AND state     = :from_state        -- read in step 3
      AND version   = :expected_version  -- from If-Match
   RETURNING *;
   ```

   * **1 row:** insert the audit row and the `request.state_changed` outbox event (both with the new version, as in the create step), commit, and respond `200` with `ETag: "<new version>"`.
   * **0 rows:** roll back and re-read the row in the tenant: none → `404 request_not_found`; otherwise → `409 request_state_conflict` with `current`.

The read in step 3 only makes error messages precise. **The guarantee is the `WHERE` clause of step 5**: no transition may decide in application code and then write without it.

```mermaid
sequenceDiagram
    autonumber
    participant A as Operator A
    participant B as Operator B
    participant RQ as requests service
    participant DB as PostgreSQL

    A->>RQ: GET request → ETag "1"
    B->>RQ: GET request → ETag "1"
    A->>RQ: POST …/assign, If-Match "1"
    B->>RQ: POST …/assign, If-Match "1"
    RQ->>DB: UPDATE … WHERE state='REQUESTED' AND version=1 (A)
    DB-->>RQ: 1 row, version 2
    RQ-->>A: 200, ASSIGNED, ETag "2"
    RQ->>DB: UPDATE … WHERE state='REQUESTED' AND version=1 (B)
    DB-->>RQ: 0 rows
    RQ-->>B: 409 request_state_conflict (ASSIGNED, version 2)
```

### List

1. **Authenticate**, then validate the query parameters (`422 validation_error`).
2. **Decode the cursor**, if any. Its encoding is an implementation choice (unpadded base64url JSON, as the Locations service uses, is suggested), but every cursor must:
   * hold the sort key (`created_at` or `updated_at`) and `id` of the last row returned, the position the next page starts after;
   * identify its order mode (queue or change feed), so it cannot be used in the other order;
   * be bound to the filters it was issued with (e.g. by carrying a hash of them), so reuse with other filters is detected;
   * never contain a `tenant_id`, other tenants' data or any count; the tenant always comes from the token.

   A cursor that cannot be decoded, has the wrong mode, or was issued for other filters → `422 validation_error`.
3. **Query one row more than `limit`**, to know whether another page exists. Queue order:

   ```sql
   SELECT * FROM requests.spf_requests
    WHERE tenant_id = :tenant_id   -- the token's tenant, or the admin's `tenant_id` parameter
      AND (:states IS NULL OR state = ANY(:states))
      AND (:location_id IS NULL OR location_id = :location_id)
      AND (created_at, id) > (:after_created_at, :after_id)   -- only with a cursor
    ORDER BY created_at, id
    LIMIT :limit + 1;
   ```

   Change-feed order is the same query with `updated_at > :updated_since`, keyset on `(updated_at, id)` and `ORDER BY updated_at, id`.
4. **Respond** with the first `limit` rows. If a further row was returned, `next_cursor` encodes the last row sent; otherwise it is `null`.

**Following changes safely.** `updated_at` is `now()`, the time the writing transaction *started*. A transaction that starts first can therefore commit after a later one, with an older `updated_at`. A client following the change feed must start its next `updated_since` a few seconds before the last `updated_at` it saw, and ignore rows whose `version` it already holds.

### Events and the outbox relay

Each create or transition stores one event in `outbox_events` in the same transaction as the change. The event, published on `dwms.requests.events` and consumed by `realtime` and `notifications`:

```json
{
  "event_id": "0b6c1f7e-2d3a-4f5b-9c8d-7e6f5a4b3c2d",
  "type": "request.state_changed",
  "occurred_at": "2026-12-09T10:20:02Z",
  "tenant_id": "district-douala-01",
  "request_id": "5b1f0c2e-8a4d-4c55-9d43-2f0e7d6b1a90",
  "location_id": "7f3a2c1e-4b5d-4e6f-8a9b-0c1d2e3f4a5b",
  "from_state": "REQUESTED",
  "to_state": "ASSIGNED",
  "version": 2,
  "actor_id": "550e8400-e29b-41d4-a716-446655440000",
  "correlation_id": "01HVXL7Q2M3N4P5R6S7T8V9W0X"
}
```

`request.created` events have `from_state: null` and `version: 1`.

**Relay.** Every replica runs this loop every `OUTBOX_POLL_INTERVAL_MS`; `SKIP LOCKED` makes replicas claim different rows, so no leader is needed.

1. In a transaction, claim a batch:

   ```sql
   SELECT id, payload FROM requests.outbox_events
    WHERE published_at IS NULL AND available_at <= now()
    ORDER BY id
    LIMIT :batch_size
      FOR UPDATE SKIP LOCKED;
   ```

2. `PUBLISH` each payload in `id` order (1-second timeout):
   * success → `UPDATE … SET published_at = now(), attempts = attempts + 1, last_error = NULL WHERE id = :id`;
   * failure → `UPDATE … SET attempts = attempts + 1, last_error = :error, available_at = now() + make_interval(secs => LEAST(power(2, attempts), 60)) WHERE id = :id` (retry after 1, 2, 4 … 60 s), then stop the batch.
   * time budget → once the batch has run for `OUTBOX_BATCH_MAX_SECONDS`, stop publishing; the remaining claimed rows stay unpublished for the next poll.
3. Commit.

The budget bounds how long a slow Redis can make one batch hold its row locks (otherwise up to `OUTBOX_BATCH_SIZE` × 1 s). These locks block only other relays, never HTTP writes.

**Delivery guarantees.** Delivery is **at least once**: a relay that crashes after `PUBLISH` but before committing publishes the event again. Replicas publish in parallel, so events for one request can also arrive out of order. Consumers therefore de-duplicate by `event_id`. A consumer that mirrors current state (`realtime`) also ignores any event whose `version` is not newer than the one it holds; a consumer that acts on each change (`notifications`) must not drop older versions, or it would skip a transition. The outbox guarantees that every event reaches Redis; Pub/Sub still drops it for a subscriber that is disconnected at that moment, and such a client recovers by re-reading. Moving the relay to a Redis Stream with consumer groups (Feature 37) would make consumption durable without changing the outbox.

### Cleanup

Hourly, on every replica (both statements are safe to run concurrently):

```sql
DELETE FROM requests.idempotency_keys WHERE expires_at < now();
DELETE FROM requests.outbox_events
 WHERE published_at < now() - make_interval(days => :outbox_retention_days);
```

### Observability

* **Logs:** structured JSON with `request_id`, `tenant_id`, the SPF request id and the outcome code. Tokens and bodies are never logged.
* **Metrics:** `requests_created_total`, `requests_transitions_total{to_state}`, `requests_cas_conflicts_total`, `requests_idempotent_replays_total`, `requests_locations_check_failures_total`, `requests_outbox_pending`, `requests_outbox_oldest_pending_seconds`, `requests_outbox_publish_failures_total`.
* **Alert:** `requests_outbox_oldest_pending_seconds > 60` (relay stuck or Redis down).

---

## Consequences

### Benefits

* **No double dispatch or lost update:** PostgreSQL serialises the conditional update, so one transition wins regardless of the number of replicas.
* **Safe retries:** a keyed retry gets the original response; a keyless one gets `409 active_request_exists` with the existing id. No second request is created either way.
* **Complete, exact history:** the change, its audit row and its event commit together, and `UNIQUE (request_id, version)` allows only one of each per version.
* **No lost events:** dashboards and notifications eventually learn of every committed change, even across Redis or service outages.
* **Simple clients welcome:** scripts and simulators can create requests without keys.

### Trade-offs and mitigations

* **Heavier writes:** each change writes three rows in one transaction instead of updating one. *Mitigation:* transitions are rare (a few per request over hours); reads are unaffected.
* **Losing operators get `409`.** *Mitigation:* the body carries the current state, so the dashboard refreshes in place.
* **Clients must send `If-Match`.** *Mitigation:* every read and write returns the `ETag`; a missing header fails fast with `428`.
* **Keyless retries get `409` instead of `201`.** *Mitigation:* `existing_request_id` identifies the request; first-party clients always send a key.
* **Creation depends on Locations.** *Mitigation:* `503` with nothing stored and the key released; clients retry with the same key.
* **Duplicate or reordered events, up to 0.5 s late.** *Mitigation:* consumers de-duplicate by `event_id` and order by `version`; 0.5 s is well within the "within seconds" propagation expected for real-time updates.
* **More moving parts** (key table, outbox table, relay, cleanup). *Mitigation:* all plain SQL on the service's own schema, no coordination between replicas, and metrics for the outbox backlog.

---

## Alternatives Considered

1. **Row locks (`SELECT … FOR UPDATE`, then `UPDATE`).** Rejected: locks are held across round-trips; contention means waiting on timeouts instead of an immediate `409`; a crashed replica holds its lock until its connection dies.
2. **Distributed lock in Redis.** Rejected: adds a second system to the critical path, and an expired lease lets two writers both succeed.
3. **Last-write-wins with later reconciliation.** Rejected: both trucks are dispatched before reconciliation runs, and the losing change vanishes from history.
4. **`SERIALIZABLE` isolation everywhere.** Rejected: aborts non-conflicting transactions and needs a retry loop around every transaction.
5. **Expected version in the body instead of `If-Match`.** Rejected: `If-Match`/`ETag` is the standard HTTP precondition and works identically on every transition.
6. **Deduplicating only on `(tenant_id, location_id)`.** Rejected as the sole protection: it cannot tell a retry from a deliberate new request after a cancellation.
7. **Mandatory `X-Idempotency-Key`.** Rejected: forces every client to manage keys while the one-active-request rule already prevents duplicate dispatch.
8. **Publishing to Redis after the commit (no outbox).** Rejected: a crash or Redis outage between commit and publish loses the event for good.
9. **Publishing to Redis inside the transaction.** Rejected: if the commit then fails, consumers see a change that never happened, and a slow Redis holds row locks.
10. **Trusting the gateway's `X-Tenant-Id` header instead of the token.** Rejected: ADR-0001 requires each service to verify the token; trusting the header would let any compromised internal caller act in any tenant. The header is kept only as a consistency check against the token.

---

## Distributed Systems Considerations

* **Partitions and failover:** creates and transitions fail with `503 service_unavailable` while the primary is unreachable, by design (consistency over availability); clients retry with backoff.
* **Read replicas:** a replica read may return an old `ETag`; the next transition then fails safely with `409`. Writes and the re-read after a CAS miss must use the primary.
* **Scaling out:** replicas need no shared lock, leader election or sticky sessions; every guarantee is enforced by PostgreSQL.
* **Clock skew:** key expiry, `locked_until` and `available_at` use the database clock; JWT validation tolerates 30 seconds of skew.

---

## Verification

| Rule | Test |
|---|---|
| One winner per transition | N concurrent `assign` calls with the same `If-Match`: one `200`, N−1 `409`, version +1, one audit row and one outbox row for that version. |
| Stale / missing / malformed `If-Match` | Old version → `409 request_state_conflict` with `current`, even when the action is no longer valid (e.g. `assign` after a cancel); none → `428`; `W/"1"` or `*` → `422`. |
| Invalid transition | `assign` on a `COLLECTED` request with its current version → `409 invalid_transition`; no audit or outbox row. |
| Idempotent create | Same key and body twice: identical response, one request. |
| Key reuse | Same key, different body → `422 idempotency_key_reused`. |
| Concurrent same key | Two simultaneous calls: one `201`, the other `409 idempotency_in_progress` or the replayed `201`. |
| Keyless retry | Without a key: `201`, then `409 active_request_exists` with the first id; one request. |
| One active request per location | Concurrent creates for one location with different keys: one `201`, one `409`. |
| Location checks | Unknown location → `404`; Locations down → `503`, no row, and the same key succeeds later. |
| Tenant isolation | Another tenant's request id → `404`, no change; the body is identical to that of a non-existent id. |
| Tenant header | `X-Tenant-Id` equal to the token's tenant → accepted; different → `403 tenant_mismatch`, no change, security event logged; `tenant_id` in a body → `422` (unknown field). |
| Tenant status | Suspended tenant → `403 tenant_suspended`; unknown tenant → `403 tenant_forbidden`. |
| Admin scope | `admin` reads and lists another tenant's requests; its transitions on another tenant's request → `404`, no change, and its creates land in its own tenant; a `supervisor` listing with another `tenant_id` → `403 tenant_forbidden`. |
| Roles | `citizen` → `403`. |
| List paging | Page through more requests than `limit` while others are created and changed: in queue order no request is skipped or repeated; in change-feed order a changed request reappears with a higher `version`; only the caller's tenant is returned, and a cursor reused with other filters → `422`. |
| Change feed | Changes committed out of `updated_at` order are still seen when the next `updated_since` starts a few seconds back. |
| Database outage | Stop PostgreSQL: create, read and transition return `503 service_unavailable`; after restart, a create retried with the same key succeeds once. |
| Atomicity | Make the audit or outbox insert fail: state and version are unchanged. |
| No lost events | Stop Redis, create a request, start Redis: the event is published and `published_at` set. |
| Relay crash | Kill the relay between `PUBLISH` and commit: the event is published again with the same `event_id`. |
| Cleanup | Expired keys and old published events are deleted; unpublished events never are. |

---

## References

* [README](../../../README.md) — [Objective 3](../../../README.md#-project-objectives), [glossary](../../../README.md#-glossary), [usage scenarios](../../../README.md#-usage--scenarios).
* [`SUB_MODULES.md`](../../../SUB_MODULES.md#group-6--requests-6-features-18-modules) — Features 30, 31, 33, 34 and their dependencies.
* [ADR-0001](ADR-0001-jwt-authentication.md) — JWT authentication and token claims.
* [`docs/api/requests.yaml`](../../api/requests.yaml) — OpenAPI specification of this service.

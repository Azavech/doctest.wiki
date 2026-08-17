# SQL Tables

## users

```mermaid
block-beta
  columns 6
  h1["Column"] h2["Type"] h3["Default"] h4["Constraints"] h5["Unique"] h6["Description"]
  a1["id"] a2["BIGSERIAL"] a3["nextval"] a4["PRIMARY KEY"] a5["yes"] a6["Surrogate key"]
  b1["email"] b2["TEXT"] b3["—"] b4["NOT NULL"] b5["yes"] b6["Login identifier"]
  c1["password_hash"] c2["TEXT"] c3["—"] c4["NOT NULL"] c5["no"] c6["Argon2id hash"]
  d1["display_name"] d2["TEXT"] d3["NULL"] d4["—"] d5["no"] d6["Shown in the UI"]
  e1["is_active"] e2["BOOLEAN"] e3["TRUE"] e4["NOT NULL"] e5["no"] e6["Soft-disable flag"]
  f1["created_at"] f2["TIMESTAMPTZ"] f3["now()"] f4["NOT NULL"] f5["no"] f6["Row creation time"]

  classDef head fill:#30363d,stroke:#8b949e,color:#e6edf3;
  class h1,h2,h3,h4,h5,h6 head
```

```sql
CREATE TABLE users (
    id            BIGSERIAL PRIMARY KEY,
    email         TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    display_name  TEXT,
    is_active     BOOLEAN NOT NULL DEFAULT TRUE,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## sessions

```mermaid
block-beta
  columns 6
  h1["Column"] h2["Type"] h3["Default"] h4["Constraints"] h5["Unique"] h6["Description"]
  a1["id"] a2["UUID"] a3["—"] a4["PRIMARY KEY"] a5["yes"] a6["Session identifier"]
  b1["user_id"] b2["BIGINT"] b3["—"] b4["FK users(id) CASCADE"] b5["no"] b6["Owning user"]
  c1["token"] c2["TEXT"] c3["—"] c4["NOT NULL"] c5["yes"] c6["Opaque bearer token"]
  d1["ip_address"] d2["INET"] d3["NULL"] d4["—"] d5["no"] d6["Client IP at creation"]
  e1["expires_at"] e2["TIMESTAMPTZ"] e3["—"] e4["NOT NULL"] e5["no"] e6["Hard expiry"]
  f1["created_at"] f2["TIMESTAMPTZ"] f3["now()"] f4["NOT NULL"] f5["no"] f6["Row creation time"]

  classDef head fill:#30363d,stroke:#8b949e,color:#e6edf3;
  class h1,h2,h3,h4,h5,h6 head
```

```sql
CREATE TABLE sessions (
    id         UUID PRIMARY KEY,
    user_id    BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token      TEXT NOT NULL UNIQUE,
    ip_address INET,
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Relationship

```mermaid
erDiagram
    users ||--o{ sessions : "has"
```

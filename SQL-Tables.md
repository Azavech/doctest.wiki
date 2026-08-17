# SQL Tables

## users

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

```mermaid
erDiagram
    users {
        bigint id PK
        text email UK
        text password_hash
        text display_name
        boolean is_active
        timestamptz created_at
    }
```

## sessions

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

```mermaid
erDiagram
    users ||--o{ sessions : "has"
    users {
        bigint id PK
    }
    sessions {
        uuid id PK
        bigint user_id FK
        text token UK
        inet ip_address
        timestamptz expires_at
        timestamptz created_at
    }
```

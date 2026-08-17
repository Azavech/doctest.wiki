# SQL Tables

## users

| Column | Type | Default | Constraints | Unique | Description |
|---|---|---|---|---|---|
| id | BIGSERIAL | `nextval` | PRIMARY KEY | yes | Surrogate key |
| email | TEXT | — | NOT NULL | yes | Login identifier |
| password_hash | TEXT | — | NOT NULL | no | Argon2id hash, never returned by the API |
| display_name | TEXT | `NULL` | — | no | Name shown in the UI |
| is_active | BOOLEAN | `TRUE` | NOT NULL | no | Soft-disable flag; false blocks login |
| created_at | TIMESTAMPTZ | `now()` | NOT NULL | no | Row creation time |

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
        id bigint PK "Surrogate key"
        email text UK "Login identifier"
        password_hash text "Argon2id hash"
        display_name text "Shown in the UI"
        is_active boolean "Default TRUE"
        created_at timestamptz "Default now()"
    }
```

## sessions

| Column | Type | Default | Constraints | Unique | Description |
|---|---|---|---|---|---|
| id | UUID | — | PRIMARY KEY | yes | Session identifier |
| user_id | BIGINT | — | NOT NULL, FK → `users(id)` ON DELETE CASCADE | no | Owning user |
| token | TEXT | — | NOT NULL | yes | Opaque bearer token |
| ip_address | INET | `NULL` | — | no | Client IP at session creation |
| expires_at | TIMESTAMPTZ | — | NOT NULL | no | Hard expiry; checked on every request |
| created_at | TIMESTAMPTZ | `now()` | NOT NULL | no | Row creation time |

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
        id bigint PK "Surrogate key"
    }
    sessions {
        id uuid PK "Session identifier"
        user_id bigint FK "Owning user, cascades on delete"
        token text UK "Opaque bearer token"
        ip_address inet "Client IP at creation"
        expires_at timestamptz "Hard expiry"
        created_at timestamptz "Default now()"
    }
```

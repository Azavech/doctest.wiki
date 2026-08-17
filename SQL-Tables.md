# SQL Tables

## users

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Type</th>
      <th>Default</th>
      <th>Constraints</th>
      <th align="center">Unique</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td>BIGSERIAL</td>
      <td><code>nextval</code></td>
      <td>PRIMARY KEY</td>
      <td align="center">yes</td>
      <td>Surrogate key</td>
    </tr>
    <tr>
      <td><code>email</code></td>
      <td>TEXT</td>
      <td>—</td>
      <td>NOT NULL</td>
      <td align="center">yes</td>
      <td>Login identifier</td>
    </tr>
    <tr>
      <td><code>password_hash</code></td>
      <td>TEXT</td>
      <td>—</td>
      <td>NOT NULL</td>
      <td align="center">no</td>
      <td>Argon2id hash, never returned by the API</td>
    </tr>
    <tr>
      <td><code>display_name</code></td>
      <td>TEXT</td>
      <td><code>NULL</code></td>
      <td>—</td>
      <td align="center">no</td>
      <td>Name shown in the UI</td>
    </tr>
    <tr>
      <td><code>is_active</code></td>
      <td>BOOLEAN</td>
      <td><code>TRUE</code></td>
      <td>NOT NULL</td>
      <td align="center">no</td>
      <td>Soft-disable flag; false blocks login</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>TIMESTAMPTZ</td>
      <td><code>now()</code></td>
      <td>NOT NULL</td>
      <td align="center">no</td>
      <td>Row creation time</td>
    </tr>
  </tbody>
</table>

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

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Type</th>
      <th>Default</th>
      <th>Constraints</th>
      <th align="center">Unique</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td>UUID</td>
      <td>—</td>
      <td>PRIMARY KEY</td>
      <td align="center">yes</td>
      <td>Session identifier</td>
    </tr>
    <tr>
      <td><code>user_id</code></td>
      <td>BIGINT</td>
      <td>—</td>
      <td>NOT NULL, FK &rarr; <code>users(id)</code> ON DELETE CASCADE</td>
      <td align="center">no</td>
      <td>Owning user</td>
    </tr>
    <tr>
      <td><code>token</code></td>
      <td>TEXT</td>
      <td>—</td>
      <td>NOT NULL</td>
      <td align="center">yes</td>
      <td>Opaque bearer token</td>
    </tr>
    <tr>
      <td><code>ip_address</code></td>
      <td>INET</td>
      <td><code>NULL</code></td>
      <td>—</td>
      <td align="center">no</td>
      <td>Client IP at session creation</td>
    </tr>
    <tr>
      <td><code>expires_at</code></td>
      <td>TIMESTAMPTZ</td>
      <td>—</td>
      <td>NOT NULL</td>
      <td align="center">no</td>
      <td>Hard expiry; checked on every request</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>TIMESTAMPTZ</td>
      <td><code>now()</code></td>
      <td>NOT NULL</td>
      <td align="center">no</td>
      <td>Row creation time</td>
    </tr>
  </tbody>
</table>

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

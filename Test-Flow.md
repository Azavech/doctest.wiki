# Test Flow

How a component test runs end to end.

```mermaid
graph TD
    A[Test runner starts] --> B[Load fixtures]
    B --> C{Mocks configured?}
    C -->|no| D[Boot real dependencies]
    C -->|yes| E[Start mock server]
    D --> F[Call service under test]
    E --> F
    F --> G{Response matches output.json?}
    G -->|yes| H[Pass]
    G -->|no| I[Fail: diff report]
    H --> J[Tear down]
    I --> J
```

## Login sequence

```mermaid
sequenceDiagram
    participant t as Test
    participant s as yc-spss
    participant i as yc-identity
    participant d as Postgres

    t->>s: POST /login (input.json)
    s->>i: validate credentials
    i->>d: lookup user
    d-->>i: user record
    i-->>s: token
    s-->>t: 200 + token (output.json)
```

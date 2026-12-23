# Figure 8 — Authentication sequence

**Proposed design.** Registration, single-use verification, session creation and logout.

```mermaid
sequenceDiagram
    actor Reader
    participant API
    participant Store
    participant Mail
    Reader->>API: Register
    API->>Store: Save pending identity and verification digest
    API->>Mail: Request verification delivery
    API-->>Reader: Neutral acknowledgement
    Mail-->>Reader: Verification link
    Reader->>API: Present proof
    API->>Store: Consume valid proof once
    Reader->>API: Sign in
    API->>Store: Check credentials and verified state
    alt Eligible
        API->>Store: Create rotated session
        API-->>Reader: Protected session cookie
        Reader->>API: Sign out
        API->>Store: Revoke session
        API-->>Reader: Clear cookie
    else Rejected
        API-->>Reader: No session issued
    end
```

## Interpretation

Verification and sign-in are independent checks. A revoked or expired session cannot authorize the next read.

[Figure register](../17-thesis/figure-register.md)

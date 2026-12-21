<!-- UniSpy Wiki sync sha256=f176e3a7d3654e7a96f8b3b3a4b279330e6b4aa92bdc49193f82336bbf0e5e76 -->
## 15. Authentication architecture

### Current game authentication

Each platform retains its game login format. For GameSpy Web Auth the [frontend Web Auth code](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/gamespy/protocols/web_services/modules/auth/abstractions/contracts.py) reads the configured RSA key for password decryption and login certificate signing. The [backend login handlers](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/protocols/gamespy/web_services/handlers.py) check credentials and issue sessions. Services that accept SDK certificate proofs use the [frontend verifier](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/verification/certificate.py) and forward the verified identity for [backend authorization](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/protocols/gamespy/certificate.py). These responsibilities are unchanged by listener TLS simplification.

```mermaid
sequenceDiagram
    participant G as GameSpy SDK
    participant F as WebServices frontend
    participant B as Backend
    G->>F: LoginProfile SOAP request
    F->>F: Parse and prepare credential digest
    F->>B: Login request over HTTP
    alt Valid profile
        B-->>F: Profile and session token
        F->>F: Create peer key and sign login certificate
        F-->>G: SOAP certificate and session header
    else Invalid credentials
        B-->>F: Login error
        F-->>G: SOAP denial
    end
```

[Partner authentication](https://github.com/GameProgressive/UniSpyServer/wiki/Partner-Authentication) handles trusted issuers and scoped grants. Game credentials, relay keys, provider signatures and service UUIDs are separate from UniSpyNet login.

### UniSpyNet login

See [authentication settings](https://github.com/GameProgressive/UniSpyServer/wiki/Configuration#authenticated-frontend-transport). The backend verifies the frontend JWT against the configured issuer and checks the game account against its subject.

```mermaid
sequenceDiagram
    participant C as UniSpyClient
    participant N as UniSpyNet
    participant F as Frontend
    participant B as Backend
    C->>N: Authenticate account
    N-->>C: Account session
    opt First launch for this issuer and account
        C->>N: Register frontend
        N-->>C: Persistent frontend UUID
    end
    C->>N: Request token for frontend UUID and launch UUID
    N-->>C: Signed frontend JWT
    C->>F: Pass JWT and UUID through stdin
    F->>B: Register over verified HTTPS
    B->>N: Fetch public signing keys on cache miss
    B->>B: Verify grant and claim listener lease
    F->>B: Send commands and open WSS subscriptions
    loop Before expiry
        C->>N: Renew grant for same instance
        C->>F: Replace token through stdin
        F->>B: Reconnect WSS and renew lease
    end
    C->>F: Close stdin on stop
    F->>B: Unregister each listener
```

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

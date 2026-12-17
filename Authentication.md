<!-- UniSpy Wiki sync sha256=64f921afd6fb5091b4d625ac116488739dbe8a81582b69b5e32b75aeade3ccc4 -->
## 15. Authentication architecture

### Current game authentication

Each platform retains its game login format. For GameSpy Web Auth the [frontend Web Auth code](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/gamespy/protocols/web_services/modules/auth/abstractions/contracts.py) reads the configured RSA key for password decryption and login certificate signing. The [backend login handlers](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/protocols/gamespy/web_services/handlers.py) check credentials and issue sessions. Services that accept SDK certificate proofs use the [backend verifier](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/protocols/gamespy/certificate.py). These responsibilities are unchanged by listener TLS simplification.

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

[Partner authentication](https://github.com/GameProgressive/UniSpyServer/wiki/Partner-Authentication) handles trusted issuers and scoped grants. Game credentials, relay keys, provider signatures and service UUIDs are separate from the future UniSpyNet login.

### Planned UniSpyNet login

**Planned only.** The frontend will load a public certificate or CA file at startup, verify the backend's identity, then log in with an account registered on UniSpyNet. The backend will issue and validate the JWT. The diagram leaves the account lookup implementation open.

```mermaid
sequenceDiagram
    participant F as Frontend
    participant B as Backend
    F->>F: Load trusted certificate file
    F->>B: Establish HTTPS
    F->>F: Verify certificate and hostname
    alt Verification fails
        F->>F: Stop before sending credentials
    else Verified backend
        F->>B: Log in with UniSpyNet account
        B->>B: Validate account
        alt Login accepted
            B-->>F: Issue JWT
            F->>B: Authenticated HTTPS commands and WSS connection
        else Login denied
            B-->>F: Reject login
        end
    end
```

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

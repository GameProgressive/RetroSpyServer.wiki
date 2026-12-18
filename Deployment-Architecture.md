<!-- UniSpy Wiki sync sha256=38fb5a0057a9574be605a67a961d2eca792c61f07a9a022b98ba7063dcf6345a -->
## 16. Deployment architecture

**Current deployment options.** Compose can group protocol containers on a server. The optional QUIC player adapter runs on the user's device. A developer can also run frontend modules locally. The [Compose guide](https://github.com/GameProgressive/UniSpyServer/wiki/Protocol-Deployment) describes profiles and port ownership.

```mermaid
flowchart TD
    subgraph Device["Player device"]
        G["Game"] --> A["Optional QUIC adapter"]
    end
    subgraph Host["Server deployment"]
        R["QUIC relay"] --> N["NATNEG"]
        F["Protocol containers"] <-->|HTTP and WS| B["Backend"]
        N -->|HTTP| B
        B --> P[("PostgreSQL")]
    end
    G <-->|Native game traffic| F
    A <-->|QUIC| R
```

**Authenticated desktop deployment.** Run the protocol adapter beside the game.

```mermaid
flowchart TD
    subgraph Device["Player device"]
        G["Game"] <-->|Native protocol| F["UniSpy frontend"]
        T["Trusted certificate file"] --> F
    end
    subgraph Server["Managed services"]
        B["Backend"] --> P[("PostgreSQL")]
    end
    F <-->|HTTPS and WSS| B
```

Local REST and WS carry sensitive data over plaintext connections. Keep them on a trusted network. Exclude request and response bodies from logs. Do not send UniSpyNet credentials or JWTs over those connections. Authenticated mode changes neither [listener defaults](https://github.com/GameProgressive/UniSpyServer/tree/develop/common/config) nor current routing.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

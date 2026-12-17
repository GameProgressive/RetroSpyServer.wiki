<!-- UniSpy Wiki sync sha256=ce13c5fec9015bd34b360be800331e430a53eb71a0ab7c2f20d4eb8236706774 -->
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

**Target deployment.** Run the protocol adapter beside the game. The transport upgrade and UniSpyNet login remain future work.

```mermaid
flowchart TD
    subgraph Device["Player device"]
        G["Game"] <-->|Native protocol| F["UniSpy frontend"]
        T["Trusted certificate file"] --> F
    end
    subgraph Server["Managed services"]
        B["Backend"] --> P[("PostgreSQL")]
    end
    F <-->|Planned HTTPS and WSS| B
```

Private REST endpoints and WS currently carry sensitive business data over plaintext connections. Keep them on a trusted network. Exclude request and response bodies from logs. Do not send UniSpyNet credentials or JWTs over those connections. The target diagram changes neither [listener defaults](https://github.com/GameProgressive/UniSpyServer/tree/develop/common/config) nor current routing.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

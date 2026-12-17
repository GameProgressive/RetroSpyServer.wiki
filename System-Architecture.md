<!-- UniSpy Wiki sync sha256=5fb254258f0ec67a21a8a5b349ef9009526b1f040113130d337ea8e13e9a221f -->
## 1. Design principles

| Status | Scope |
| --- | --- |
| **Implemented** | Native game listeners, shared contracts, HTTP commands, WebSocket events, database transactions shared listener TLS, duplicate UUID rejection and optional relay paths. |
| **In progress** | Device-side frontend deployment. |
| **Planned** | UniSpyNet account login, backend-issued JWTs, HTTPS and WSS with backend identity verification. |

Keep the game adapter small. Treat software on a player's device as user-controlled. The backend must validate each operation against authoritative state. Routing identifiers and embedded game compatibility keys provide no proof of account ownership.

## 2. System architecture

The frontend owns the game socket. Its location depends on the deployment. Solid arrows below carry runtime traffic. Dotted arrows show Python imports.

```mermaid
flowchart TD
    G["Game client"] <-->|Native packets| F["Protocol frontend"]
    F -->|HTTP POST| B["FastAPI backend"]
    B -->|HTTP response| F
    B -->|WebSocket events| F
    B <-->|SQL and notifications| P[("PostgreSQL")]
    F -.-> C["Shared core package"]
    B -.-> C
```

The frontend initiates WebSocket subscriptions. The event arrow shows the direction of application messages. Gameplay datagrams can take a separate path described in section 13.

## 3. Project structure

Each deployable Python package ships with its own copy of [core](https://github.com/GameProgressive/UniSpyServer/tree/develop/src/core). The diagram shows allowed dependency directions. Integration tests can import both applications.

```mermaid
flowchart TD
    I["Integration tests"] --> F["src/frontends"]
    I --> B["src/backends"]
    F --> FL["Frontend library"]
    B --> BL["Backend library"]
    F --> C["src/core"]
    B --> C
    FL --> C
    BL --> C
```

| Package | Responsibility | Entry point or reference |
| --- | --- | --- |
| Frontends | Listen, decode, translate and reply | [GameSpy launcher](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/app.py) and platform launchers |
| Backends | Validate, authorize, transact and publish | [FastAPI application](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/routers/home.py) |
| Core | Shared models, configuration and protocol definitions | [Contracts](https://github.com/GameProgressive/UniSpyServer/tree/develop/src/core/contracts) and [settings](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/core/settings.py) |
| Integration | Exercise both sides across the contract boundary | [Integration suites](https://github.com/GameProgressive/UniSpyServer/tree/develop/src/tests/integration) |

Use relative imports within a service, including its applications and
contracts. Import other services, shared libraries and Core by absolute
package name. Versioned protocols and individual Web Services modules
have separate boundaries. Run `python scripts/ci/import_style.py` from
the repository root to check static imports.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

<!-- UniSpy Wiki sync sha256=b01413b12289699e0f1ba298f1787a7fbb8c3f17dc642c2b138494d7f4b38550 -->
## 4. Frontend architecture

[ServicesFactory](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/abstractions/server_launcher.py) coordinates lifecycle. Each concrete service binds a configuration name, client class and transport. For command-based protocols the [switcher](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/abstractions/switcher.py) parses a frame and dispatches its commands in order.

```mermaid
flowchart TD
    S["ServiceBase"] --> N["Network service"]
    N --> C["Connection and ClientBase"]
    C --> W["SwitcherBase"]
    W --> H["CmdHandlerBase"]
    H -->|Local command| R["Build native response"]
    H -->|Business command| A["BackendClient"]
    A -->|Typed result| R
    R -->|Write to game| C
```

Some protocols retain session state in the frontend. The gateway path binds the peer and connection to a REST sender. It can route returned deliveries to other sockets in the same process group.

### Additional protocol listeners

Protocols live under `frontends/<family>/protocols/<module>`. Each leaf
owns abstractions, aggregates, applications and contracts following the
Presence Search Player layout. Its directory.py implements PSP searches
only. Shared Query Report and SOAP sockets belong to the parent service.
Server Browser has separate versioned listeners.

The [listener runtime](https://github.com/GameProgressive/UniSpyServer/wiki/Supported-Protocols) accepts only the named listeners in
`core.contracts.listeners`. Socket framing, TLS, peer addresses and bounded
reads live in the frontend. The frontend assigns opaque connection IDs and
sends a binary-safe shared model to a private REST endpoint.
The backend handles each business command in a database transaction.
It returns a typed response with optional deliveries. TCP destinations
must be live handles in the same frontend group. UDP replies use sockets
already bound for that protocol. Run cooperating listeners together.
The NATNEG-hosted [session relay](https://github.com/GameProgressive/UniSpyServer/wiki/UDP-Relay) reactor forwards admitted datagrams
locally after a trusted allocation.

Each protocol launcher instantiates its own service classes. The
service client selects a switcher. Each handler declares its request,
result and response types. Stateful protocols inject a connection-bound
REST sender so one socket can carry several independently validated commands.
Medius channel state and codecs live in `frontends/sony_computer_entertainment/library/medius`.
Nintendo uses shared Pokémon codecs. The ranking host routes GTS and Plaza requests directly to their switchers.
Compose starts one container per protocol. Companion sockets share process-local routing.
For a standalone module use, for example,
`python -m frontends.electronic_arts.protocols.fesl.applications.server_launcher`.
This starts all listeners belonging to that module.

### Nintendo DWC

The [DWC launcher](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-DWC) uses the common service lifecycle and
the dwc protocol identifier. The frontend owns HTTP framing, socket peer
identity, request size limits and one-frame Global Terminal TCP connections.
Shared Pydantic models preserve binary requests and responses across the
private REST API. The backend dispatches to DWC handlers, each
with a single SQLAlchemy transaction. GameStats2 routes Pokémon requests
locally. NAS issues scoped grants through the partner authentication service.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

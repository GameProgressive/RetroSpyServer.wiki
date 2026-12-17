<!-- UniSpy Wiki sync sha256=1c6e13b26c1f4ace33470a5356a041c06875fdb409e66e5d79506b67bdd7695d -->
## 10. Service lifecycle

The [launcher](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/abstractions/server_launcher.py) prepares bound sockets before starting the serving loops. The [registry](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/services/register.py) uses a PostgreSQL transaction lock to serialize competing claims for a UUID, including the first registration when no row exists.

ServiceBase uses the configured server_id unchanged for registration,
heartbeat, shutdown, protocol requests and routed WebSockets. Assign each
concurrently running listener a distinct UUID, including copies on different
devices. The random instance UUID identifies the lease owner only.

```mermaid
flowchart TD
    A["Read configured UUID and bind socket"] --> B["POST register"]
    B -->|Online UUID| C["409 and stop startup"]
    B -->|Accepted| D["Registered"]
    B -->|Temporary network failure| E["Log and schedule retry"]
    D --> F["Start serving and subscribe as needed"]
    E --> F
    F --> G{"Next lifecycle action"}
    G -->|Every 30 seconds| H["Renew or retry registration"]
    H -->|Success| G
    H -->|Registration conflict| C
    H -->|Heartbeat error| I["Log and retry on next tick"]
    I --> G
    G -->|Shutdown| J["Unregister owned lease"]
```

| Identifier | Source | Scope |
| --- | --- | --- |
| `server_id` | Listener configuration | Stable registration and routing address |
| `instance` | UUID generated when constructing a service | Lease owner for renewals and shutdown |
| Connection ID | Frontend gateway | Live socket in its routing group |
| User ID / profile ID | Backend account records | Account and game identity |

A duplicate online UUID returns HTTP 409 even across protocol and service names. A startup conflict unwinds the group and unregisters its successful claims. A transient backend failure can leave listeners serving while registration retries. A rejected heartbeat does not automatically replace an owner.

The registry reports a lease offline after 90 seconds without renewal. Explicit shutdown releases it immediately. Once another instance claims the UUID, the old instance cannot renew or revoke the new lease. Historical rows remain available for discovery.

Use POST /services with optional protocol, name, server_id and online filters.
Keep discovery and backend REST on a trusted network. The unused public
/token placeholder has been removed. Per-protocol provider identities use
[signed partner authentication](https://github.com/GameProgressive/UniSpyServer/wiki/Partner-Authentication). See [listener TLS](https://github.com/GameProgressive/UniSpyServer/wiki/Listener-TLS).

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

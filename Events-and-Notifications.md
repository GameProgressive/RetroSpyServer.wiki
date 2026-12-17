<!-- UniSpy Wiki sync sha256=922925ec76b396803d3cb4c6e86d6d9582685e6ed1b5ae4b0cfe0b73e9784abb -->
## 12. Events and notifications

A command has a direct HTTP reply. Other connected players can receive events independently. The diagram traces a cross-worker Chat delivery. A notification carries the event ID, while the stored row carries the body.

```mermaid
sequenceDiagram
    participant A as Sender frontend
    participant B as Backend writer
    participant P as PostgreSQL
    participant W as Subscriber worker
    participant F as Recipient frontend
    A->>B: POST chat command
    B->>P: Store broker event and notify in transaction
    B->>P: Commit
    P-->>W: NOTIFY event UUID
    W->>P: Read event by UUID
    P-->>W: Event body
    W-->>F: WebSocket delivery
    F->>F: Deliver to matching local sessions
```

### PostgreSQL notifications

Chat and Query Report each use a dedicated LISTEN connection per backend
worker. Each authenticated BFMC subscription uses one more. Use direct
connections or session pooling. Budget these in addition to the SQLAlchemy
pool. A notification carries a UUID, so large messages and repeated messages
in one transaction work without exposing the body to every database listener.
Workers read the body from common.broker_events. Events expire after five
minutes and subsequent writes prune expired rows in batches. Delivery is
best effort. Listeners reconnect but do not replay missed notifications.

Subscriptions carry server events. Send commands and heartbeats over HTTP. A client application message on an event-only subscription closes it with code 1008. See the [Chat router](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/routers/gamespy/chat.py) and [Query Report router](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/routers/gamespy/query_report.py).

### Shared chat service

`backends.services.chat.service.ChatService` runs inside the backend.
Each membership adapter binds one authenticated user and one transaction.
The service looks up the channel, optionally creates it, evaluates admission
and writes membership only on success. The caller commits or rolls back.
Protocol adapters supply scoped recipients and encode the returned routes.
A missed private lookup produces no channel delivery.

| Behavior | GameSpy PeerChat | SCE MLS |
| --- | --- | --- |
| Membership | Create missing channels, enforce invites and bans | Lock an existing lobby, count other players and enforce capacity |
| Broadcast | One event per frontend, then local fan-out | One delivery per live connection except the sender |
| Private message | Registered nickname to frontend and TCP endpoint | Account in the same application, even outside the lobby |
| Delivery | PostgreSQL broker and WebSocket | Medius response deliveries |

GameSpy and SCE retain their own identities, wire formats and session
lifecycles. The shared code does not bridge messages between protocols.

The common schema holds the original protocol tables. Read-only views
`common.chat_channels` and `common.chat_members` expose a shared directory.
Join on protocol, application and channel_id together. These views omit
passwords, tokens and network endpoints. Restrict access to trusted backend
roles. Protocol visibility rules still apply to public listings.

GP resolves the authenticated namespace's contacts through ChatService.
Either direction of a block suppresses messages, invites and status updates.
The GPCM frontend delivers to verified local sessions in that namespace.
RoomDirectory manages ChatClub ownership, quotas and title conflicts.
The Arcade adapter retains subscription checks, private password encryption
and channel name generation. Directory entries do not create live sessions.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

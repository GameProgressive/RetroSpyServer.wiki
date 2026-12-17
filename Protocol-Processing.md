<!-- UniSpy Wiki sync sha256=618beb6076c85aba834aa04be364c4ace46cf477207f1c71808c89389b0f7cce -->
## 8. Protocol processing

Follow a successful GameSpy PeerChat `NICK` command from a connected player. The [frontend handler](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/gamespy/protocols/chat/applications/handlers.py) checks the command before the [Chat router](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/routers/gamespy/chat.py) invokes the [backend handler](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/protocols/gamespy/chat/handlers.py).

```mermaid
sequenceDiagram
    participant G as Game
    participant F as Chat frontend
    participant B as Chat backend
    participant D as PostgreSQL
    G->>F: NICK player
    F->>F: Parse IRC line into NickRequest
    F->>B: POST NickHandler with info and data
    B->>D: Resolve user and update nickname
    D-->>B: Flush succeeds
    B->>B: Build NickResult and commit
    B-->>F: Return result with nick_name
    F->>F: Update local nickname and build NickResponse
    F-->>G: Welcome line
```

Two branches change this path. An unauthenticated `NICK *` fails the local login check before any HTTP request. For an authenticated `NICK *`, the backend checks for a usable existing nickname. The frontend renders protocol errors in the game's format. The [backend client](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/network/backend_client.py) avoids replaying potentially mutating POSTs after a transport failure.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

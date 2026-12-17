<!-- UniSpy Wiki sync sha256=b0f781bd598a7b7ca0cac0be26f979d0b60f5ed58334ffbaada72c42323be78c -->
## 17. Adding a protocol

Use [Presence Search Player](https://github.com/GameProgressive/UniSpyServer/tree/develop/src/frontends/gamespy/protocols/presence_search_player) as a reference for a conventional command. Follow `Check` for a single result and `Nicks` for a collection. Review the [repository conventions](https://github.com/GameProgressive/UniSpyServer/blob/develop/AGENTS.md) first.

```mermaid
flowchart TD
    A["Capture success and error fixtures"] --> B["Define shared types"]
    B --> F["Implement parser and wire response"]
    B --> H["Implement router, handler and data access"]
    F --> T["Round-trip test"]
    H --> T
    T --> L["Check listener configuration and deployment"]
    L --> CI["Run boundary checks and protocol suites"]
```

1. Define the Pydantic request fields, validation, results, enums and error
   data in `src/core/contracts/<protocol>`. Keep protocol versions separate.
   Common data types live in `base.py`, `http_data.py` and `websocket.py`.
2. Implement `gs_parse` on a frontend subclass of the shared request.
   Keep wire encoding and error rendering in the frontend. Existing frontend
   import paths re-export shared results and enums for compatibility.
3. Type the backend request envelope with the shared request class. Raise
   shared exceptions. Keep SQLAlchemy sessions and router dependencies local
   to the backend. Keep socket ownership and SDK-specific parsing local to
   the frontend.
4. Add a round-trip test and a packet replay. Verify both successful and
   failed responses. See `src/frontends/tests/library/transport/shared_contract_tests.py`.

In backend request modules, import `backends.library.abstractions.contracts`
as `lib`, `core.contracts.base` as `core` and the matching request module
as `fnt`. Use `fnt_<service>` when several request modules share a file.
Each service defines a RequestBase subclass of lib.RequestBase. Concrete
requests specialize only the data field. The envelope inherits info from
lib.RequestBase. For example, Chat NICK uses `core.contracts.chat.requests.NickRequest`.
The frontend parser produces a subclass, and the backend validates JSON
into the plain shared class without importing the parser.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

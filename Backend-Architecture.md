<!-- UniSpy Wiki sync sha256=5269c7c6c70e11f4a979f88a4a4fbbc824dfc269b1ecc01e56594e7466059113 -->
## 5. Backend architecture

FastAPI validates the envelope before the router selects a handler. [HandlerBase](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/library/abstractions/handler_base.py) opens a transaction in `handle()`. The caller owns the transaction when it calls `handle_in_session()`.

```mermaid
flowchart TD
    A["FastAPI route"] --> B["Validate request envelope"]
    B --> C["Enter SQLAlchemy transaction"]
    C --> D["Check command and operate on data"]
    D --> E["Construct result and response"]
    E --> F["Commit and return"]
    D -->|Exception| G["Roll back"]
    E -->|Exception| G
    G --> H["Map error for frontend"]
```

### Backend protocol packages

The standard service layout under `src/backends/protocols/<family>` uses four modules.
Server Browser uses one package per version.

- `requests.py` defines and validates the inbound contract.
- `handlers.py` uses `HandlerBase` to coordinate validation, data operations,
  result construction and response construction. Use `handle_in_session` when
  composing operations inside the caller's transaction.
- `responses.py` declares the response type used by the handler. Payloads
  travel in `DataResponse.result`. Acknowledgements use `OKResponse`.
- `data.py` contains persistence operations or the service's external data access.
  Shared stores and protocol codecs can be used by several services.

Keep package initializers free of business logic. Register routes in
`src/backends/routers/<family>`. Shared registration and partner authentication
live under `common`. Run `python scripts/ci/architecture.py` from the repository
root to check package boundaries, module presence and direct storage calls.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

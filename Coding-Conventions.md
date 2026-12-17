<!-- UniSpy Wiki sync sha256=ea9192ca177723347737be08e97405886976983c34f73070793fd15ed1142850 -->
# Coding conventions

Declare per-instance attributes on the class for type checking. Initialize mutable state inside the constructor so that two connections cannot share buffers.

```python
class ConnectionState:
    pending: list[bytes]

    def __init__(self) -> None:
        self.pending = []
```

Keep wire parsing and response encoding in the frontend. Share requests and results through Core. Use backend handlers for persistence and transaction boundaries. See [the protocol checklist](https://github.com/GameProgressive/UniSpyServer/wiki/Adding-a-Protocol#17-adding-a-protocol) and [contributing guidelines](https://github.com/GameProgressive/UniSpyServer/wiki/Contributing).

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/Contribute.md)

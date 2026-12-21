<!-- UniSpy Wiki sync sha256=2b99df398d139f1ef13819840a070e5f2c4cf5eb1d6812672fbb79995177fd74 -->
## 11. Database architecture

The backend uses one PostgreSQL database with multiple schemas. The diagram groups schemas by purpose. The boxes within PostgreSQL name actual schemas.

```mermaid
flowchart TD
    H["Backend handlers and services"] --> S["SQLAlchemy session"]
    S --> P[("PostgreSQL")]
    P --> C["common"]
    P --> G["gamespy"]
    P --> E["ea, sce, dwc"]
    P --> A["activision, bioware, team17, public_api"]
```

| Storage | Examples |
| --- | --- |
| `common` | Frontend registrations, broker events, partner authentication and shared chat views |
| `gamespy` | Accounts, profiles, game state and GameSpy-specific sessions |
| Platform schemas | Platform-specific persistence with shared services where required |

[Engine setup](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/library/database/engine.py) owns connection pooling. [Database models](https://github.com/GameProgressive/UniSpyServer/tree/develop/src/backends/library/database) map tables. PostgreSQL initializes the [service schemas](https://github.com/GameProgressive/UniSpyServer/wiki/Database-Setup) on a fresh volume. The backend opens connections without changing the schema.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

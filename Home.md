<!-- UniSpy Wiki sync sha256=a19decd07760455a032d4499c59fbdeff4b6c6202a7326e0fe7a4072f5036788 -->
# UniSpyServer

UniSpyServer brings legacy multiplayer services to a Python stack. Protocol frontends speak the game's native wire format. A FastAPI backend handles business rules and stores shared state in PostgreSQL.

## Where to start

| Your goal | First steps |
| --- | --- |
| Connect a game | Check [compatibility](https://github.com/GameProgressive/UniSpyServer/wiki/Compatibility), then [choose a connection method](https://github.com/GameProgressive/UniSpyServer/wiki/Connecting-to-a-Server). |
| Host a server | Follow [Quick start](https://github.com/GameProgressive/UniSpyServer/wiki/Quick-Start) and select a [protocol deployment](https://github.com/GameProgressive/UniSpyServer/wiki/Protocol-Deployment). |
| Upgrade an installation | Back up your data and follow [database migrations](https://github.com/GameProgressive/UniSpyServer/wiki/Database-Migrations). |
| Understand the code | Start with [architecture](https://github.com/GameProgressive/UniSpyServer/wiki/Architecture), then follow a [Chat command](https://github.com/GameProgressive/UniSpyServer/wiki/Protocol-Processing#8-protocol-processing). |
| Add a protocol | Read [the implementation checklist](https://github.com/GameProgressive/UniSpyServer/wiki/Adding-a-Protocol#17-adding-a-protocol) and [testing guide](https://github.com/GameProgressive/UniSpyServer/wiki/Testing-Architecture#18-testing-architecture). |

## Platforms

[GameSpy](https://github.com/GameProgressive/UniSpyServer/wiki/GameSpy-Services) · [Nintendo DWC](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-DWC) · [Electronic Arts](https://github.com/GameProgressive/UniSpyServer/wiki/EA-FESL-and-Theater) · [Sony](https://github.com/GameProgressive/UniSpyServer/wiki/Sony-Network) · [Other publishers](https://github.com/GameProgressive/UniSpyServer/wiki/Supported-Protocols)

## Project status

This guide follows the **develop** branch. The current internal API uses HTTP and WebSockets. Keep it on a trusted network. Device-side deployment, UniSpyNet login, JWTs and backend HTTPS are described in the [roadmap](https://github.com/GameProgressive/UniSpyServer/wiki/Roadmap).

[Source and credits](https://github.com/GameProgressive/UniSpyServer/blob/develop/.github/README.md) · [UniSpySDK](https://github.com/GameProgressive/UniSpySDK) · [GameSpyDocs](https://github.com/GameProgressive/GameSpyDocs) · [Report an issue](https://github.com/GameProgressive/UniSpyServer/issues/new/choose)

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/wiki/home.md)

<!-- UniSpy Wiki sync sha256=973975045d53ffe841fe13ef3bc8244dde3760cf32715795e188ea3f78b6f7b0 -->
# Roadmap

| Stage | Scope |
| --- | --- |
| Implemented | Native game listeners, shared contracts, HTTP commands, WebSocket events, per-UUID registration ownership, optional QUIC relay and shared game-facing TLS. |
| In progress | Running the protocol frontend on the user's device while maintaining existing deployment options. |
| Planned | Load a trusted certificate at startup, verify the backend over HTTPS and WSS, then log in with a registered UniSpyNet account. The backend issues and validates JWTs. |

See [authentication](https://github.com/GameProgressive/UniSpyServer/wiki/Authentication#15-authentication-architecture) and [deployment](https://github.com/GameProgressive/UniSpyServer/wiki/Deployment-Architecture#16-deployment-architecture) for the separate current and target diagrams. GameSpy Web Auth has its own certificate flow.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/wiki/roadmap.md)

<!-- UniSpy Wiki sync sha256=715790af46441480e115394e13747d9c5adf2ed2f1e53f085c47e93f9ebd879b -->
# Nintendo DWC

DWC adds 11 services to the Python frontend and backend. Global Terminal has
one TCP port for each generation, so enabling everything registers 12 listeners.
GameSpy and Nintendo run independently.

## Database

DWC uses the same PostgreSQL database and [upgrade sequence](https://github.com/GameProgressive/UniSpyServer/wiki/Database-Migrations)
as GameSpy. Existing installations keep their data. DWC creates no default
issuer, catalog of title keys, live events or downloadable game files.

## Start the processes

Keep port 8080 on a private network accessible only to trusted frontends. Each publication API has its own credential.

Use Python 3.12 and configure common/config/nintendo_wifi_connection.json. Apply the migration and set
the required backend credentials for each service before restarting the
backend. The following example uses one local frontend and one backend.
Run each command in its own shell with the shared settings.

```sh
PYTHONPATH=src python -m uvicorn backends.routers.home:app --host 127.0.0.1 --port 8080
```

```sh
docker compose -f docker/compose/frontends/nintendo_wifi_connection.yml up -d
```

To run only NAS, use `PYTHONPATH=src python -m frontends.nintendo_wifi_connection.protocols.nintendo_authentication_server.applications.server_launcher`.

## Listener reference

Edit the corresponding entry in `common/config/nintendo_wifi_connection.json` to change the
listening address and port. The last column identifies the rate limit prefix.

| Registry name | Transport and port | Configuration prefix |
| --- | --- | --- |
| [NAS](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-NAS) | HTTP 8090 | NAS |
| [GameStats2](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-GameStats2) | HTTP 18087 | DWC_GAMESTATS2 |
| [DLS1](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-DLS1-and-WiiApp) | HTTP 8091 | DLS1 |
| [WAPP](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-DLS1-and-WiiApp) | HTTP 8098 | WAPP |
| [WiiConnect24](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-Wii) | HTTP 8097 | WIICONNECT24 |
| [MKWRace](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-Wii) | HTTP 8086 | MKW_RACE |
| [PokemonGTS](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-GTS) | HTTP 8087 | PKMN_GTS |
| [PokemonValidation](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-Pokemon) | HTTP 8088 | PKMN_VLDT |
| [PokemonGameSync](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-Pokemon) | HTTP 8089 | PKMN_GAMESYNC |
| [PokemonPlaza](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-Pokemon) | HTTP 8092 | PKMN_PLAZA |
| [PokemonGlobalTerminalGen4](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-Pokemon) | TCP 12400 | PKMN_GLOBAL_TERMINAL_GEN4 |
| [PokemonGlobalTerminalGen5](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-Pokemon) | TCP 12401 | PKMN_GLOBAL_TERMINAL_GEN5 |

Plaza uses 8092 to avoid the NAS port on a shared host. GameStats2 dispatches
Pokémon title requests locally, sharing the GTS and Plaza challenge stores
with the dedicated listeners. Set each listener's `_MAX_REQUESTS_PER_SEC_PER_IP`
using the same prefix to override its 120 requests per second per peer.
Zero disables this limit. The frontend uses the direct TCP peer address.
A reverse proxy counts as one peer. Never grant CSV access to an untrusted
proxy's IP. Restrict `/internal/` routes at the network boundary.

Verify startup from the backend host. A service registration indicates a
running listener. Individual titles still need their configuration.

```sh
curl -fsS http://127.0.0.1:8080/services -H 'Content-Type: application/json' --data '{"info":{"server_id":"00000000-0000-4000-8000-000000000001","client_ip":"127.0.0.1","client_port":8080},"data":{"protocol":"dwc","online":true}}'
curl -fsS http://127.0.0.1:8090/
```

## Client compatibility

NAS requires a password by default. For clients that omit it, review the
[legacy policy and partner rules](https://github.com/GameProgressive/UniSpyServer/wiki/Nintendo-NAS) before enabling compatibility
on an isolated network. Configure the NAS issuer, its allowed game names,
the DLS1 host and private GameStats2 keys. Game Sync sessions are issued
by a trusted provider. No public token minting endpoint is provided.

For TLS, use a dedicated external TLS proxy for the desired HTTP listener.
Keep legacy protocols disabled on public networks. Test each game's
routing, certificate chain and downloadable assets on the intended console.

## Compose

The migration service includes DWC on both new and existing volumes.

```sh
docker compose -f docker/compose/env.yml up -d
```

After updating the DWC defaults in src/core/module_settings.py, start the optional profile.

```sh
docker compose -f docker/compose/compose.yml --profile dwc up -d --build
```

This profile publishes the default ports. Adjust mappings for your network
and restrict access before starting it. Use container-reachable backend,
database addresses. Keep secrets outside the mounted source tree.

## Internal ranking exchange

GameStats2 resolves a title's stream parameters through the protected REST
route before decoding a signed ranking operation. The salt stays on the
backend. The frontend submits parsed fields and the challenge proof, including
a failure indication when decoding fails. The backend consumes the challenge
in the business transaction. Avoid retrying a lost response to a mutation.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/dwc/README.md)

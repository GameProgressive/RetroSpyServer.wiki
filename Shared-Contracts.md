<!-- UniSpy Wiki sync sha256=0ffdb872f44bfd4761f01cc827ccfdc211ab4817776ab62471dd9de3dd91d08a -->
## 6. Shared core and contracts

A shared type defines what crosses the REST boundary. The frontend adds parsing behavior. The backend validates the JSON payload against the shared type. The same arrangement applies to typed results and protocol errors.

```mermaid
flowchart LR
    F["Frontend parser"] -->|Extends| Q["Core request"]
    B["Backend envelope"] -->|Types data as| Q
    H["Backend handler"] -->|Creates| R["Core result"]
    W["Frontend encoder"] -->|Reads| R
```

See [base models](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/core/contracts/base.py), [HTTP data](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/core/contracts/http_data.py), [gateway models](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/core/contracts/gateway.py) and the [frontend envelope builder](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/network/envelope.py).

### Internal HTTP migration

Deploy the backend, frontends, service discovery clients and probes together.
Standard internal command routes accept POST envelopes with two top-level keys.
The frontend populates `info` with the listener UUID and socket peer. Service
tasks use the listener address and port. Business fields go inside `data`.
WebSocket connections carry real-time events. In UniSpyNet mode each connection requires a frontend JWT and an active listener lease. Individual services may require their own credentials.

```sh
curl -fsS http://127.0.0.1:8080/services -H 'Content-Type: application/json' \
  --data '{"info":{"server_id":"00000000-0000-4000-8000-000000000001","client_ip":"127.0.0.1","client_port":8080},"data":{"online":true}}'
```

For /health, /health/live and /health/ready use an empty object for data.
For /services/register, /services/heartbeat and /services/unregister send
config and instance in data. For SAKE file transfers send metadata and a
URL-safe base64 payload in data. Download responses remain binary.

## 9. Request, result and response

The word *response* refers to two different objects. The backend response carries structured data. The frontend response builds the bytes or text accepted by the game.

```mermaid
classDiagram
    CoreNickRequest <|-- FrontendNickRequest
    BackendNickRequest --> CoreNickRequest : data
    BackendNickResponse --> NickResult : result
    FrontendNickResponse --> NickResult : _result
    class FrontendNickRequest {
        gs_parse()
    }
    class NickResult {
        str nick_name
    }
    class FrontendNickResponse {
        build()
        sending_buffer
    }
```

The diagram prefixes same-named classes with their layer for clarity. In code, trace [frontend NickRequest](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/gamespy/protocols/chat/contracts/requests.py), [core NickRequest](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/core/contracts/chat/requests.py), [backend NickRequest](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/protocols/gamespy/chat/requests.py), [NickResult](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/core/contracts/chat/results.py) and the [wire response](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/gamespy/protocols/chat/contracts/responses.py). Legacy requests may retain an empty raw field or HTTP metadata. Keep binary payloads separate from routing fields.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

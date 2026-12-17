<!-- UniSpy Wiki sync sha256=53bb7fa2ce9a285433c7c036d54c7545701cfb89a0ab2e983384f6c4dcccbc47 -->
## 7. Network architecture

### Shared network library

Import generic TCP, UDP, HTTP and WebSocket support from `frontends.library`.
Use ServerParams to set worker limits and shutdown grace. Supply a connection
subclass for framing or a socket handler for a raw transport. Each protocol
keeps its parser, message boundaries and error mapping. The GameSpy imports
remain available as adapters. The common library cannot import a protocol.

The class hierarchy below covers the shared transports. Protocol adapters may specialize the handler class or supply connection-specific framing.

```mermaid
classDiagram
    NetworkServiceBase <|-- TcpService
    NetworkServiceBase <|-- UdpService
    NetworkServiceBase <|-- HttpService
    TcpService <|-- SSLService
    HttpService <|-- HttpsService
    TcpService ..> TlsAcceptor : optional
    HttpService ..> TlsAcceptor : optional
```

| Transport | Examples | Implementation |
| --- | --- | --- |
| TCP or TLS over TCP | GameSpy Chat, EA FESL, BlazeRedirector, Sony NP | [TCP](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/network/tcp_handler.py) · [Gateway listeners](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/network/listener.py) |
| UDP | Query Report, NATNEG, NPUDP | [UDP](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/network/udp_handler.py) |
| HTTP or HTTPS | GameSpy WebServices | [HTTP](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/network/http_handler.py) |
| WebSocket client | Backend event subscriptions | [WebSocket](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/network/websocket.py) |

## 14. SSL and encryption

TLS runs inside the bounded HTTP or TCP worker. The shared [TlsAcceptor](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/network/tls/acceptor.py) selects the handshake before giving the stream to the application handler. The same listener identity serves modern and explicitly enabled legacy clients.

```mermaid
flowchart TD
    A["Accepted TCP connection"] --> B{"TLS enabled?"}
    B -->|No| C["Plain stream"]
    B -->|Yes| D{"Legacy compatibility enabled?"}
    D -->|No| M["Modern TLS"]
    D -->|Yes| E{"Inspect ClientHello"}
    E -->|Modern| M
    E -->|Supported legacy format| L["Legacy handshake"]
    M -->|Success| H["HTTP or TCP handler"]
    L -->|Success| H
    C --> H
    M -->|Failure| X["Close connection"]
    L -->|Failure| X
```

| Listener | Policy |
| --- | --- |
| WebServices | HTTP by default, optional direct HTTPS |
| FESL and FESLServer | Configurable TLS on TCP |
| BlazeRedirector | TLS required |
| NP | Modern TLS only. NPUDP remains UDP. |

The [embedded identity](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/library/network/tls/identity.py) is distributed with the frontend. Treat it as public. A failed handshake closes the connection without falling back to plaintext. See [TLS settings](https://github.com/GameProgressive/UniSpyServer/wiki/Listener-TLS) for legacy opt-in. GameSpy Web Auth certificates remain separate.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

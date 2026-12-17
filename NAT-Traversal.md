<!-- UniSpy Wiki sync sha256=45dfc35ce98183aef259a91e058640858dd5d7d0a25eeacda1a72dfac569ec50 -->
## 13. NAT traversal and QUIC relay

GameSpy NATNEG coordinates peer negotiation. In the optional QUIC deployment each player runs an adapter that accepts the game's UDP packets. The relay forwards negotiation packets to NATNEG. Authorized peers can switch to a direct path.

```mermaid
flowchart TD
    A["Game A"] <-->|Local UDP| L["Player adapter A"]
    B["Game B"] <-->|Local UDP| R["Player adapter B"]
    L <-->|QUIC| Q["QUIC relay"]
    R <-->|QUIC| Q
    Q <-->|Negotiation over UDP| N["NATNEG listener"]
    N <-->|Business commands| API["Backend API"]
    L <-->|Authorized direct QUIC| R
```

The two gameplay paths are alternatives. Relayed gameplay passes through the relay. Direct gameplay runs between adapters. Neither requires an HTTP request per game datagram. The [QUIC guide](https://github.com/GameProgressive/UniSpyServer/wiki/QUIC-Relay) covers player keys, UDP ports, path selection and troubleshooting. The [NATNEG session relay](https://github.com/GameProgressive/UniSpyServer/wiki/UDP-Relay) also supports local UDP forwarding after allocation.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

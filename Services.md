The following services/GameSpy servers are supported:

| Service | Full Name | Name in XML configuration | Status | Notes |
| ------- | :-------: | :---------: | :----: | :---: |
| PlayerSearch | GameSpy Presence: Search Manager Server | GPSP | Working (85%) | Missing "searchusers", "others", "profilelist",  "productmaching", "checknicks", and several functions with UniqueNickname handling (like NewUser). | 
| PlayerSpy | GameSpy Presence: Connection Manager Server | GPCM | Working (70%) | Missing a thread to drop player connection after a timeout, some functions (like newuser) and profile picture upload are missing. Profile info flags should not work correctly. |
| QueryReport2 | GameSpy Query Reporting 2 Server | QR2 | Not working | It worked on the legacy C++ code, it only had an hard-coded availability check. |
| PeerChat | GameSpy IRC Chat Server | PCHAT | Not working | The initial structure was done on the C++ legacy code. |
| NatNeg | GameSpy NAT Negotiation Server | NATNEG | Not working| It worked on the legacy C++ code, it misses a real handling of the two remaning IPs (natneg2 and natneg3). |

The following services are missing:
- [ ] CDKey
- [ ] QueryReport2/Status
- [ ] PeerChat
- [ ] Game Status
- [x] Nat Negotiation (Implemented on the legacy C++ code)
- [ ] Server Browser
- [ ] Brigades
- [ ] Advertisement
- [ ] Sake
- [ ] Patching Server
- [ ] Master Server (motd, master1, ...)
- [x] GPCM (Implemented on the legacy C++ code, moving into the C# code)


## Connecting the Game to the Server
There are currently 3 methods to connect a game into the Server.

1. [Patching the game](https://github.com/GameProgressive/RetroSpyServer/wiki/Game-Patching)
2. [Patching the hosts file](https://github.com/GameProgressive/RetroSpyServer/wiki/Hosts-Patching)
3. [Using a DNS Server](https://github.com/GameProgressive/RetroSpyServer/wiki/DNS-Server)

DNS server is the optimal choice for games that you cannot patch, but it does not support advanced security and you might need to patch the game in any case if the games uses a secure http connection.

Hosts file is recommended only for development purpose (as it does not require hosting any server), it will only work on the system where hosts file is supported.

Patching the game is the optimal choice for any need, it allows to bypass secure connection or allow the system to use a secure connection by modifying the GameSpy's domain.

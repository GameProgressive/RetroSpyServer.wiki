<!-- UniSpy Wiki sync sha256=62488ce0cfeb567cf1370ce9b005a187dd966cc1f8f42caf8948f79642a12b47 -->
# Start a GameSpy test server

Use a fresh checkout of `develop`, Python 3 and Docker Compose v2. Run the following commands from the repository root. For an existing deployment, follow the [upgrade guide](https://github.com/GameProgressive/UniSpyServer/wiki/Database-Migrations) first.

```sh
python3 docker/configure.py
cd docker/compose
docker compose up -d --build --wait
docker compose --profile gamespy up -d --build
docker compose --profile gamespy ps
```

The first command creates private configuration and credentials. Keep them out of version control. Check that PostgreSQL and the backend are healthy and the selected listeners are running. Use [service discovery](https://github.com/GameProgressive/UniSpyServer/wiki/Service-Lifecycle#10-service-lifecycle) from a trusted host to check active registrations.

If you see HTTP 409, check for a duplicate configured listener UUID. If a listener cannot bind, check its TCP or UDP port. For all profiles and shutdown commands see [Docker deployment](https://github.com/GameProgressive/UniSpyServer/wiki/Docker-Deployment). For a disconnected host use the [offline guide](https://github.com/GameProgressive/UniSpyServer/wiki/Offline-Deployment).

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/wiki/quick-start.md)

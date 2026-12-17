<!-- UniSpy Wiki sync sha256=c4c006e37ae02c617a7b38925148b4b3435fbcbe6601798f9c97c5a3ab87f70f -->
## 18. Testing architecture

```mermaid
flowchart TD
    F["Frontend tests"] --> P["Packet parsing and native replies"]
    B["Backend tests"] --> D["Validation, transactions and storage"]
    I["Integration tests"] --> X["Frontend to backend round trips"]
    P --> C["CI coverage and checks"]
    D --> C
    X --> C
    C --> L["Live SDK and deployment checks"]
```

### Imports and test layout

Keep packet parsing, serialization, encryption, transport and mock boundary
tests under `src/frontends/tests/<platform>/<service>/`. They run with only
the frontend and Core packages on the project import path. Use
`PYTHONPATH=src python -m frontends.tests.test_runner` to run them locally.
Pass `--list` to inspect discovered modules.

Keep business rules, persistence and backend API tests under
`src/backends/tests/<platform>/<service>/`. Use shared Core types for
request data, enums and exceptions. Run `PYTHONPATH=src python -m backends.tests.test_runner`
locally or add `--list` to inspect discovery. Tests requiring disposable
PostgreSQL are opt-in outside CI.

Place tests exercising both sides under `src/tests/integration/<platform>/<service>/`.
This includes parsing client packets before calling a backend handler.
Integration tests can reuse frontend packet fixtures and backend helpers.
Transaction helpers live in `tests.integration.support`.
Use `PYTHONPATH=src python -m tests.test_runner --integration-only` to list
integration suites. Omitting the flag lists backend and integration suites.

CI runs the frontend, backend and integration suites in separate processes
and combines coverage. Only integration tests have both application packages
on the project import path. Each runner discovers `*_tests.py` recursively
and lists manual exceptions explicitly. Run legacy replays that write data
only against disposable databases with the required fixtures.

### Checks

Run `python scripts/ci/architecture.py` from the repository root. The check
includes function-local imports and literal dynamic imports. Integration
tests may import both services. Live CI jobs expose only one service and
core to each Python process via separate search paths. See [CI](https://github.com/GameProgressive/UniSpyServer/wiki/CI-CD)
for disposable service requirements.

For the registration changes, run the [registry tests](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/backends/tests/common/registry/service_registry_tests.py) and [two-listener integration test](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/tests/integration/common/frontend_registration_tests.py) with disposable PostgreSQL. Verify that only one concurrent claim succeeds and the losing instance cannot revoke the winner. The [transport tests](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/tests/library/network/tls_tests.py) cover HTTPS, secure TCP, plaintext rejection and legacy handshakes.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/docs/architecture.md)

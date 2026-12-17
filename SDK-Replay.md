<!-- UniSpy Wiki sync sha256=711d0de231a4501ee4693789becfae193936e9f93d5bfe449281f6ba67b33377 -->
# UniSpySDK contract replay

From the server root with the frontend dependencies installed:

```bash
export PYTHONPATH="$PWD/src"
python -m unittest -v frontends.tests.gamespy.sdk.sdk_contract_tests
```

The two tests cover 16 distinct packet pairs. No running SDK, database or service is needed. The captured private IP is replaced with 192.0.2.1.

To repeat the live exchange, build Samples/headless from UniSpySDK at the commit pinned in [UniSpy CI](https://github.com/GameProgressive/UniSpyServer/blob/develop/.github/workflows/ci.yml) on Linux. Leave loopback UDP ports 27900 and 27901 free and run:

```bash
python -m frontends.tests.gamespy.sdk.sdk_loopback /tmp/sdk-probe
```

Each line is request hex followed by response hex. Only accept a run if the script exits successfully. The loopback adapter calls the frontend parsers, handler response construction and binary builders directly. It bypasses normal dispatch and backend uploads. The SDK must acknowledge all required INIT packets. Dynamic addresses and ports may differ on each run.

---

[Source on develop](https://github.com/GameProgressive/UniSpyServer/blob/develop/src/frontends/tests/gamespy/sdk/SDK.md)

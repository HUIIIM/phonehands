# dual-demo

One script, both engines: read 20 matches via API, then simulate an API
403 and watch the device engine take over automatically.

This is the "API died, the task didn't" demo video (script A in the proposal).

**Zero-risk trial entry (MV1005)**: this demo is the repo's no-device,
no-account trial entry point. Run it in the named fake mode:

```bash
npm run demo -- --fake     # or: node dual-demo.ts --fake
```

`--fake` means simulated devices: everything is a mock (mock API server,
mock WDA) — no real network, no real device, no real account. A successful
run ends with the RESULT banner ("60 matches read across 3 calls. API died;
the task didn't.") and the unified envelope output
(`{ ok, backend, latency_ms, degraded, evidence }`).

(Phase 1 — demo spec only.)

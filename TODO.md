# TODO: Host Link Communication .NET

Current active TODOs only.

## Current Status

- [ ] Library: Remove the raw-frame trace hook. PLC Scope 3.0.0 records one line per request instead and no longer needs it.
  - Public API: `KvHostLinkClient.TraceHook`, `HostLinkTraceFrame`, `HostLinkTraceDirection`.
  - Internals in `KvHostLinkClient.cs`: `FireTrace`, `FireOwnedTrace`, and the frame copy that is made only for tracing.
  - Tests: replace the `TraceHook` probes in `KvHostLinkTransportTests`, `OverhaulConcurrencyAndAggregateTests`, and `QualityOverhaulContractTests` with checks on the test server side.
  - Breaking change: release it as the next major version. PLC Scope 2.4.1 and earlier still use the hook, so update PLC Scope first.

# Contributing to `blood-x402`

`blood-x402` splits pure cryptographic/protocol code (`packages/x402-core`) from HTTP middleware (`packages/x402-http`). Both workspace packages declare **`caps: []`** and zero FFI — HTTP transport, facilitator calls, and offline signing are injected via Blood services (`HttpTransport`, `Facilitator`, `OfflineSigner`).

## Non-Negotiable Invariants

- **Keep `x402_core` and `x402_http` at `caps: []` and zero FFI:** Never add host `.Net`, `.Fs`, `.Clock`, or `.Process` dependencies; keep `x402_http`'s dependency as `Dep { name: "x402_core", caps: [] }` (never `.Path`).
- **Safe paywall & spend caps:** Keep `502 Bad Gateway` for `TransportFailed` (including inconsistent `success: true` receipts) to reduce retry double-charge risk, and never weaken `TrustedAssetPolicy` or `max_amount_atomic`.
- **Independent cryptographic vectors:** Any change to secp256k1, RFC 6979, or EIP-712/EIP-3009 signing must remain byte-for-byte compatible with `eth-account` and the 16 independent reference vectors.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 85
```

Contributions are dual-licensed under **`MIT OR Apache-2.0`**.

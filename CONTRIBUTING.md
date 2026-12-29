# Contributing to `blood-x402`

`blood-x402` splits pure cryptographic/protocol code (`packages/x402-core`, **`caps: []`**, zero FFI) from HTTP middleware (`packages/x402-http`, `[.Net, .Clock]`).

## Non-Negotiable Invariants

- **`x402_core` stays `caps: []` and zero-FFI:** Never add network, disk, or clock capabilities to `x402_core`.
- **Fail-closed paywall & spend caps:** Never return `402` on ambiguous/inconsistent settlement receipts (`502` prevents client double-charging), and never weaken `TrustedAssetPolicy` or `max_amount_atomic`.
- **Independent cryptographic vectors:** Any change to secp256k1, Keccak-256, RFC 6979, or EIP-712/EIP-3009 signing must remain byte-for-byte compatible with `eth-account` and Python arbitrary-precision reference vectors.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --ubsan
blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 85
```

Contributions are dual-licensed under **`MIT OR Apache-2.0`**.

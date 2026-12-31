# `blood-x402` — Agent & Contributor Guide

Pure-Blood HTTP 402 (x402) workspace: offline EIP-3009 USDC signer (`x402_core`, `caps: []`) & service-injected spend-capped client/paywall (`x402_http`, `caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show x402_core.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `packages/x402-core/u256.blood & secp256k1.blood` — Pure-Blood 256-bit & secp256k1 ECDSA signing/recovery
- `packages/x402-core/eip712.blood & protocol.blood` — EIP-712 / EIP-3009 typed-data hashing and x402 v1 header codecs
- `packages/x402-http/types.blood, client.blood, paywall.blood` — Service-injected spend-capped HTTP 402 client and paywall middleware
- `packages/*/*_tests.blood` — Golden EIP-3009/x402 vectors, spend-cap, fuzz, and benchmark suites

## 3. Hard Invariants
- Keep both `packages/x402-core` and `packages/x402-http` at `caps: []` with zero C bindings and zero floats.
- Enforce spend caps, recipient/asset bindings, and replay windows fail-closed.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```

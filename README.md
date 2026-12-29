# `blood-x402`

> **Experimental / Pre-Alpha — Unaudited:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`) with a pure-Blood secp256k1 implementation that has **not** undergone constant-time or cryptographic audit (and Blood's `secp256k1` scalar multiplication uses variable-time double-and-add; local key copies are best-effort zeroized). Do **not** use with real mainnet funds or production private keys.

**`blood-x402`** is an HTTP 402 ([x402 v1](https://github.com/coinbase/x402)) agentic stablecoin payment SDK written in [Blood](https://github.com/anomalyco/blood), split strictly along Blood's compile-time capability boundary:

| Workspace Member | Capabilities (`package.blood`) | Purpose |
| :--- | :--- | :--- |
| **`x402_core`** | **`caps: []` (ZERO capabilities, ZERO FFI)** | EIP-712 domain & struct hashing, EIP-3009 USDC `TransferWithAuthorization` signing (RFC 6979 low-S, exact `HALF_N`, strict `v ∈ {27, 28}`) & `ecrecover`, official x402 v1 camelCase JSON + Base64 header codecs, and `TrustedAssetPolicy` enforcement |
| **`x402_http`** | `caps: [.Net, .Clock]` (`x402_core` dep granted `caps: []`) | Server-side `402 Payment Required` paywall middleware (`502` on facilitator transport errors), swappable `Facilitator`, `HttpTransport`, and `OfflineSigner` services, and spend-capped autonomous agent client (`fetch_with_x402` returning `FetchOutcome`) |

## Security & Protocol Properties

- **Compile-time signer isolation:** `x402_core` declares `caps: []`, `x402_http` grants `Dep { name: "x402_core", ..., caps: [] }`, and `fetch_with_x402` delegates signing through the `OfflineSigner` service so raw private-key bytes never need to enter `.Net`-capable client code.
- **Trusted asset & domain pinning (`TrustedAssetPolicy`):** The client refuses offers whose `network`, `asset` contract, `extra.name`, `extra.version`, or `resource` do not match the caller's pinned policy, clamps `maxTimeoutSeconds` to `max_validity_seconds`, and scans all offers in `accepts[]` to select a valid offer within `max_amount_atomic`.
- **Canonical x402 v1 wire compatibility:** Uses official camelCase JSON keys (`x402Version`, `maxAmountRequired`, `payTo`, `maxTimeoutSeconds`, nested `extra: { name, version }`, `validAfter`, `validBefore`, `transaction`, optional `errorReason`) and canonical decimal integer parsing (`^(0|[1-9][0-9]*)$`).
- **No production mock facilitator:** Local verification facilitators live strictly inside test modules (`priv layer TestOnlyFacilitator`), never in production exports.

## Install

```sh
# Pure offline protocol & EIP-3009 signing core (caps: [])
blood pkg add github:blood-finance/blood-x402@v0.1.0 --path packages/x402-core

# HTTP 402 paywall middleware & spend-capped client
blood pkg add github:blood-finance/blood-x402@v0.1.0 --path packages/x402-http
```

## Verification & Benchmarks

Verified byte-for-byte against independent Ethereum EIP-712 & EIP-3009 golden vectors (Hardhat account #0 `0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266`, Base Mainnet USDC domain separator, RFC 6979 `(r, s, v)`, exact `SECP256K1_HALF_N` low-S boundary, and `ecrecover`), plus adversarial tests for asset substitution, domain spoofing, multi-offer selection, expiry margins, and `502` facilitator transport failures.

Measured on Apple Silicon (`macos-arm64`, Blood `0.0.26`, `-O3`):

```sh
blood check
blood lint
blood test
blood test --release --engine native
blood bench --samples 10 --min-ms 150
```

| Benchmark | Median | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `x402_core.bench_header_roundtrip` | **618.9 ns/iter** | 628.2 ns/iter | 1.9 MiB | Base64 + camelCase x402 v1 JSON `X-PAYMENT` encode + decode (~1.62M headers/sec) |
| `x402_core.bench_sign_eip3009` | **784.3 µs/iter** | 813.2 µs/iter | 1.9 MiB | Pure-Blood zero-FFI EIP-712 + RFC 6979 secp256k1 sign (~1,275 sigs/sec) |

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).

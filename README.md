# `blood-x402`

> **Experimental / Pre-Alpha — Unaudited:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`) with a pure-Blood secp256k1 implementation that uses variable-time double-and-add scalar multiplication and best-effort local buffer zeroization. Amounts use `u64` atomic units (EIP-3009 EOA signatures with `v ∈ {27, 28}`; smart-wallet ERC-1271/6492 is out of scope for `v0.1.0`). Do **not** use with real mainnet funds or production private keys.

**`blood-x402`** is an HTTP 402 ([x402 v1](https://github.com/coinbase/x402)) agentic stablecoin payment SDK written in [Blood](https://github.com/anomalyco/blood), split cleanly along Blood's compile-time capability boundary:

| Workspace Member | Capabilities (`package.blood`) | Purpose |
| :--- | :--- | :--- |
| **`x402_core`** | **`caps: []` (ZERO capabilities, ZERO FFI)** | EIP-712 domain & struct hashing, EIP-3009 USDC `TransferWithAuthorization` signing (RFC 6979 low-S, exact `HALF_N`, strict `v ∈ {27, 28}`) & `ecrecover`, official x402 v1 camelCase JSON + Base64 header codecs, and `TrustedAssetPolicy` validation |
| **`x402_http`** | `caps: [.Net, .Clock]` (`x402_core` dep granted `caps: []`) | Server-side `402 Payment Required` paywall middleware (`400` on malformed headers, `502` on facilitator outages or inconsistent `success: true` receipts), swappable `Facilitator`, `HttpTransport`, and `OfflineSigner` services, and per-request spend-capped agent client (`fetch_with_x402` returning `FetchOutcome`) |

## Security & Protocol Properties

- **Capability-free signing core + signer separation:** `x402_core` declares `caps: []` and `x402_http` grants `Dep { name: "x402_core", ..., caps: [] }`. `fetch_with_x402` accepts an `OfflineSigner` service rather than raw private keys (integrators are responsible for ensuring their `OfflineSigner` layer performs no network/disk I/O).
- **Per-request trusted asset & domain pinning (`TrustedAssetPolicy`):** The client refuses offers whose `network`, `asset` contract, `extra.name`, `extra.version`, `resource`, `payTo`, or positive validity window do not satisfy the pinned policy, tolerates non-EVM offers in mixed-network `accepts[]` lists (e.g. Solana `extra.feePayer`), and scans all eligible offers to pick the first within the per-request `max_amount_atomic` spend cap. Callers implementing looping agents should also enforce a cumulative session budget and inspect `FetchOutcome.settlement`.
- **Safe paywall settlement handling:** `serve_paywalled` returns `400` on malformed `X-PAYMENT`, attaches `X-PAYMENT-RESPONSE` on failed settlements, verifies `settlement.payer == authorization.from`, `settlement.network == policy.requirements.network`, and a valid 32-byte `0x` transaction hash before invoking `on_paid`, and maps any inconsistent `success: true` receipt or facilitator transport error to `502 Bad Gateway` (never `402`) to prevent double-charging. Note: `serve_paywalled` settles before invoking `on_paid`.
- **Canonical x402 v1 wire compatibility:** Official camelCase JSON keys, strict single-document JSON parsing (rejecting trailing garbage), canonical decimal integer parsing (`^(0|[1-9][0-9]*)$`), and zero production mock facilitators (`priv layer TestOnlyFacilitator` lives only in tests).

## Install

```sh
# Pure offline protocol & EIP-3009 signing core (caps: [])
blood pkg add github:blood-finance/blood-x402@v0.1.0 --path packages/x402-core --name x402_core

# HTTP 402 paywall middleware & spend-capped client
blood pkg add github:blood-finance/blood-x402@v0.1.0 --path packages/x402-http --name x402_http
```

## Verification & Benchmarks

Verified byte-for-byte against independent Ethereum EIP-712 & EIP-3009 golden vectors (Hardhat account #0 `0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266`, Base Mainnet USDC domain separator, RFC 6979 `(r, s, v)`, exact `SECP256K1_HALF_N` low-S boundary, and `ecrecover`), plus adversarial tests for payer/network/tx-hash receipt inconsistencies, mixed-network challenges, trailing JSON rejection, asset substitution, and `400`/`502` HTTP semantics.

Measured on Apple Silicon (`macos-arm64`, Blood `0.0.26`, `-O3`):

```sh
blood check
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --ubsan
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

- **Sanitizers & Fuzzing:** Clean under `--guard=underflow`, `--ubsan`, `--asan`, 16 independent Python arbitrary-precision RFC 6979 / secp256k1 vectors, and `--fuzz 5s` (**14,556 cases**, 1,204 edges, 0 failures).
- **Mutation Testing:** Verified with [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants) at **87.05% raw kill rate (168/193 viable mutants; 100% on `x402-http` and `u256.blood`, ~99% non-equivalent, 0 unviable)** across 17 focused tests.

| Benchmark | Median | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `x402_core.bench_header_roundtrip` | **618.9 ns/iter** | 628.2 ns/iter | 1.9 MiB | Base64 + camelCase x402 v1 JSON `X-PAYMENT` encode + decode (~1.62M headers/sec) |
| `x402_core.bench_sign_eip3009` | **784.3 µs/iter** | 813.2 µs/iter | 1.9 MiB | Pure-Blood zero-FFI EIP-712 + RFC 6979 secp256k1 sign (~1,275 sigs/sec) |

## Contributing & Security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).

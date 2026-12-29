# `blood-x402`

> **Experimental / Pre-Alpha — Unaudited:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`) with a pure-Blood secp256k1 implementation that has **not** undergone constant-time or cryptographic audit. Do **not** use with real mainnet funds or production private keys.

**`blood-x402`** is an HTTP 402 ([x402](https://github.com/coinbase/x402)) agentic stablecoin payment SDK written in [Blood](https://github.com/anomalyco/blood), split strictly along Blood's compile-time capability boundary:

| Workspace Member | Capabilities (`package.blood`) | Purpose |
| :--- | :--- | :--- |
| **`x402_core`** | **`caps: []` (ZERO capabilities, ZERO FFI)** | EIP-712 domain & struct hashing, EIP-3009 USDC `TransferWithAuthorization` signing (RFC 6979 low-S) & `ecrecover`, `std.crypto.Secret` support, x402 Base64/JSON header codecs, and spend-cap enforcement |
| **`x402_http`** | `caps: [.Net, .Clock]` (`x402_core` dep granted `caps: []`) | Server-side `402 Payment Required` paywall middleware, swappable `Facilitator` & `HttpTransport` services, and spend-capped autonomous agent client (`fetch_with_x402`) |

## Why Blood for Agentic Payments?

Because `x402_core` declares `caps: []` — and `x402_http` explicitly grants `Dep { name: "x402_core", ..., caps: [] }` — the Blood compiler guarantees that **nothing inside the private-key signing package can open a network socket (`.Net`), write to disk (`.Fs`), read environment variables (`.Env`), or spawn a process (`.Process`)**.

Paired with mandatory `max_amount_atomic` spend caps on the client, an autonomous AI agent is protected against both key exfiltration inside the signer and rogue `402` servers demanding \$10,000 for a \$0.01 API call.

## Install

```sh
# Pure offline protocol & EIP-3009 signing core (caps: [])
blood pkg add github:blood-finance/blood-x402@v0.1.0 --path packages/x402-core

# HTTP 402 paywall middleware & spend-capped client
blood pkg add github:blood-finance/blood-x402@v0.1.0 --path packages/x402-http
```

## Verification & Benchmarks

Verified byte-for-byte against independent Python / Ethereum EIP-712 & EIP-3009 golden vectors (Hardhat account #0 `0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266`, Base Mainnet USDC domain separator, RFC 6979 `(r, s, v)`, and `ecrecover`).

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
| `x402_core.bench_header_roundtrip` | **421.2 ns/iter** | 424.3 ns/iter | 1.8 MiB | Base64 + JSON `X-PAYMENT` encode + decode (~2.37M headers/sec) |
| `x402_core.bench_sign_eip3009` | **888.1 µs/iter** | 910.4 µs/iter | 1.8 MiB | Pure-Blood zero-FFI EIP-712 + RFC 6979 secp256k1 sign (~1,126 sigs/sec) |

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).

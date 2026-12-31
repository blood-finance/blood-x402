<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-x402 — Offline EIP-3009 USDC signer & spend-capped HTTP 402 agentic payment SDK" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Offline EIP-3009 USDC signer &amp; spend-capped HTTP 402 agentic payment SDK.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-88.60%25-238636?style=flat-square" alt="Mutation kill rate 88.60%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, Apple M4 Max) |
| :--- | :--- |
| **Capability Isolation** | `x402_core`: `caps: []` · `x402_http`: `caps: []` (service-injected, zero FFI) |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint · 17/17 VM & `-O3` · `--guard=underflow` · `--asan` *(note: `--ubsan` also passes, instruments C/ObjC only)* |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (7,952–14,556 cases / 1,195–1,204 edges observed across runs) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **88.60%** (171/193 killed, **0 unviable**, **100%** on `x402-http` & `u256.blood`) |
| **Golden Vectors** | **16/16** independent `eth-account` / arbitrary-precision Python secp256k1 + RFC 6979 low-S vectors |
| **Native `-O3` Speed** | `header_roundtrip`: **618.9 ns** (~1.62M/s) · `sign_eip3009`: **784.3 µs** (~1,275 pure-Blood sigs/s, quiet M-series) |

## Security & Protocol Properties

- **Zero host capabilities & signer separation:** Both `x402_core` and `x402_http` declare `caps: []` and zero FFI; `fetch_with_x402` accepts an `OfflineSigner` service rather than raw private keys. Callers supply trustworthy timestamps (`now_unix`) and fresh, unpredictable 32-byte nonces.
- **Trusted asset & domain pinning (`TrustedAssetPolicy`):** The client refuses offers whose `network`, `asset` contract, `extra.name`, `extra.version`, `resource`, or positive validity window do not satisfy the pinned policy, checks `payTo` address syntax (recipient allowlisting, if required, is the caller's responsibility), tolerates non-EVM offers in mixed-network `accepts[]` lists (e.g. Solana `extra.feePayer`), and selects the first eligible offer within the per-request `max_amount_atomic` spend cap. Looping agents should also enforce a cumulative session budget and inspect `FetchOutcome.settlement`.
- **Paywall settlement semantics:** `serve_paywalled` returns `400` on malformed `X-PAYMENT`, calls `Facilitator.settle` directly before invoking `on_paid`, attaches `X-PAYMENT-RESPONSE` when a returned settlement response has `success: false`, verifies `settlement.payer == authorization.from`, `settlement.network == policy.requirements.network`, and syntactic 32-byte `0x` transaction hash validity (not on-chain finality), and maps `TransportFailed` (including inconsistent `success: true` receipts or facilitator transport errors) to `502 Bad Gateway` to reduce ambiguous retry double-charge risk (standard payment errors like `FacilitatorRejected` / `ReplayDetected` / `Core` return `402`, and `on_paid` may return any status).
- **Canonical x402 v1 wire parsing:** Official camelCase JSON keys, strict single-document JSON parsing (rejecting trailing garbage), canonical decimal integer parsing (`^(0|[1-9][0-9]*)$`), and zero production mock facilitators (`priv layer TestOnlyFacilitator` lives only in tests).

## Install

```sh
# Pure offline protocol & EIP-3009 signing core (caps: [])
blood pkg add github:blood-finance/blood-x402@v0.1.1 --path packages/x402-core --name x402_core

# HTTP 402 paywall middleware & spend-capped client (service-injected, caps: [])
blood pkg add github:blood-finance/blood-x402@v0.1.1 --path packages/x402-http --name x402_http
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "x402_core"
        source: .Git {
            url: "https://github.com/blood-finance/blood-x402"
            tag: "v0.1.1"
            path: "packages/x402-core"
        }
        caps: []
    }
    Dep {
        name: "x402_http"
        source: .Git {
            url: "https://github.com/blood-finance/blood-x402"
            tag: "v0.1.1"
            path: "packages/x402-http"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map x402_core && blood map x402_http
```

> Star `blood-x402` to keep zero-FFI EIP-3009 signing, spend-capped agent paywalls, and x402 v1 golden vectors handy.

## Verification & Benchmarks

Verified byte-for-byte against 16 independent `eth-account` / arbitrary-precision Python secp256k1 & RFC 6979 golden vectors (including Hardhat account #0 `0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266`, Base Mainnet USDC domain separator, exact `SECP256K1_HALF_N` low-S boundary, and `ecrecover`), plus adversarial tests for inconsistent receipts, mixed-network challenges, trailing JSON rejection, asset substitution, and `400`/`402`/`502` HTTP semantics.

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

- **Sanitizers & Fuzzing:** Clean across 17 tests under `--guard=underflow`, `--asan`, and timed VM `--fuzz 5s` (0 failures).
- **Mutation Testing:** Verified unfiltered with [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants) (`blood-mutants --repo . --workers 8`) at **88.60% raw kill rate (171/193 viable mutants, 0 unviable, 0 timeouts)** — **100%** on `x402-http` (`client.blood` 4/4, `paywall.blood` 14/14, `types.blood` 11/11) and `u256.blood` (33/33), `protocol.blood` **93.15%** (68/73), `eip712.blood` **86.67%** (13/15), `secp256k1.blood` **65.12%** (28/43).

| Benchmark | Sampled Median (`-O3`, quiet M-series) | Peak RSS | Notes |
| :--- | ---: | ---: | :--- |
| `x402_core.bench_header_roundtrip` | **618.9 ns/iter** | 1.9 MiB | Base64 + camelCase x402 v1 JSON `X-PAYMENT` encode + decode (~1.62M headers/sec) |
| `x402_core.bench_sign_eip3009` | **784.3 µs/iter** | 1.9 MiB | Pure-Blood zero-FFI EIP-712 + RFC 6979 secp256k1 sign (~1,275 sigs/sec) |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).

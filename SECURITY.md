# Security Policy (`blood-x402`)

> **Pre-Alpha / Unaudited:** `blood-x402` uses a pure-Blood variable-time secp256k1 implementation with best-effort local zeroization (with Keccak-256 and HMAC-SHA256 from Blood's unaudited `std.crypto`). **Do not use with real mainnet funds or production private keys.**

## Security Scope

High-priority issues for `blood-x402` include:
- EIP-712 / EIP-3009 signing malleability, low-S bypass, or `ecrecover` forgery
- `TrustedAssetPolicy` bypass (asset/network/EIP-712 domain substitution) or `max_amount_atomic` spend-cap bypass
- Paywall receipt verification flaws leading to unpaid access or misleading `402` retries after ambiguous settlement
- JSON / Base64 parser smuggling or trailing-garbage acceptance

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Private Vulnerability Reporting** ("Security" → "Report a vulnerability") with a minimal reproducer.

# bobcrypt

**bobcrypt — the cryptography category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/libsodium | jedisct1/libsodium | 5d2e7e38d6616a52c86aad0de17993db7fa7bdf0 |
| libs/openssl | openssl/openssl | 3288865622d88a81e97c387b3e2a8d9223969c37 |
| libs/botan | randombit/botan | ad33c67faadf6f93f8b32cd7dbd86018e57c9485 |
| libs/mbedtls | Mbed-TLS/mbedtls | 597f3930559bc7826fec0452b39cbabf7e73ccc1 |

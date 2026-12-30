# Third-Party Notices and Attribution

This package (`base58_bech32`) is an independent, clean-room implementation of Base58, Base58Check,
CB58, Bech32 (BIP-173), Bech32m (BIP-350), SegWit (BIP-173/350/341), BCH error localization and
correction, Crockford Base32, Z-Base32, Z85 (ZeroMQ RFC 32), and Ascii85/Adobe85 written in pure
Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero external dependencies, compatible with native LLVM
targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream References Studied

### 1. `Nullus157/bs58-rs`
- **Repository:** <https://github.com/Nullus157/bs58-rs>
- **Commit studied:** `e4a65a9ec641f26b61fb20518b51e83efd6352a0`
- **Original License:** Dual-licensed under Apache-2.0 OR MIT
- **Original Copyright:** Copyright (c) 2016 The bs58-rs / roaring-rs developers and contributors

Standard alphabet definitions (`BITCOIN`, `MONERO`, `RIPPLE`, `FLICKR`), custom alphabet validation
semantics, Base58Check (double-SHA256) and Avalanche CB58 (single-SHA256 tail-4) checksum layouts,
buffer-write behavior, and official test vectors (`tests/cases.rs`, `tests/encode.rs`,
`tests/decode.rs`) were studied from `Nullus157/bs58-rs` and re-implemented idiomatically in pure
Blood with chunked `2^32 <-> 58^5` limb acceleration.

### 2. `rust-bitcoin/rust-bech32`
- **Repository:** <https://github.com/rust-bitcoin/rust-bech32>
- **Commit studied:** `f74fae31bee1417b0f33f707cb77319b392bcbc3`
- **Original License:** MIT
- **Original Copyright:** Copyright (c) 2017 Clark Moody, Andrew Poelstra, Tobin Harding, and the rust-bitcoin developers

`Hrp` validation and case-insensitive equality semantics, `Fe32` GF(32) log/antilog arithmetic,
BIP-173/BIP-350/SegWit encoding and decoding rules, error-correction test vectors (`correction.rs`),
and all official BIP-173 / BIP-350 test suites were studied from `rust-bitcoin/rust-bech32` and
re-implemented idiomatically in pure Blood.

## Specifications & Algorithms Implemented Clean-Room

- **Bitcoin Base58 & Base58Check** (<https://en.bitcoin.it/wiki/Base58Check_encoding>) and **Avalanche CB58**.
- **BIP-173** — Base32 address format for native v0-16 witness outputs (Bech32).
- **BIP-350** — Bech32m format for v1+ witness addresses.
- **BIP-341** — Taproot: SegWit version 1 spending rules.
- **Douglas Crockford Base32** (<https://www.crockford.com/base32.html>) including optional mod-37 check symbol.
- **Z-Base32** — Zooko's human-oriented base-32 encoding.
- **ZeroMQ RFC 32 (Z85)** (<https://rfc.zeromq.org/spec/32/>) — ZeroMQ Base-85 encoding algorithm.
- **Adobe Ascii85 / PostScript Base85** — with `'z'` zero-block compression and `<~ ... ~>` framing.

# Changelog

All notable changes to `base58_bech32` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Base58, Base58Check & CB58 (`base58.blood`):**
  - Official alphabets `Alphabet.BITCOIN`, `Alphabet.MONERO`, `Alphabet.RIPPLE`, `Alphabet.FLICKR`,
    `Alphabet.CB58`, plus validated custom 58-byte ASCII alphabets (`Alphabet.new`, `Alphabet.from_str`)
    backed by O(1) 256-byte reverse lookup tables.
  - Chunked `2^32 <-> 58^5` limb engine in `u64` (20× fewer inner-loop iterations than byte-at-a-time
    conversion, zero divisions in the decode inner loop, zero reverse pass, and a 32-limb stack fast
    path with zero heap temporaries up to 112 raw bytes / 170 Base58 chars).
  - Full `encode` / `encode_with` / `encode_into` / `encode_into_bytes` / `encode_into_slice`,
    `decode` / `decode_with` / `decode_into` / `decode_into_bytes` / `decode_into_slice`,
    double-SHA256 Base58Check (`encode_check`, `encode_check_version`, `decode_check`,
    `decode_check_version`), and Avalanche single-SHA256 tail-4 CB58 (`encode_cb58`,
    `encode_cb58_version`, `decode_cb58`, `decode_cb58_version`) powered by pure `std.crypto.sha256`.
- **Bech32 (BIP-173), Bech32m (BIP-350), SegWit (BIP-341 Taproot) & BCH Error Correction (`bech32.blood`):**
  - Validated `Hrp` (1..=83 printable ASCII `33..=126`, rejects mixed-case, case-insensitive `Eq`/`Ord`/`Hash`,
    built-in `Hrp.BC`, `Hrp.TB`, `Hrp.BCRT`), `Fe32` GF(32) field arithmetic, and `ChecksumVariant`
    (`Bech32`, `Bech32m`, `NoChecksum`).
  - Branchless 32-entry LUT `polymod_step` / `polymod`, strict `convert_bits` / `convert_bits_into`
    (8↔5 bits), streaming zero-temp-alloc `bech32_encode_into` / `segwit_encode_into`, standard 90-char
    limit codecs plus `bech32_encode_unchecked_length` / `bech32_decode_unchecked_length` for long
    BOLT11 invoices and Nostr identifiers.
  - Strict SegWit codec enforcing v0 = Bech32 + 20/32B program and v1..=16 = Bech32m + 2..=40B program.
  - Zero-alloc BCH syndrome error localization (`locate_errors`, `locate_errors_segwit`), single-char
    recovery (`suggest_fix`, `suggest_fix_segwit`, handling both in-alphabet substitutions and
    out-of-alphabet erasures), and up-to-3 erasure recovery (`correct_erasures`) via GF(32) linear solve.
- **Human-Safe & High-Density Extra Codecs (`extra_codecs.blood`):**
  - **Crockford Base32** (case-insensitive, `I`/`L`→`1`, `O`→`0`, optional hyphens, grouped output,
    optional mod-37 check symbol `*~$=U`, plus canonical `u64` integer codec).
  - **Z-Base32** (Zooko's human-oriented alphabet, case-insensitive, strict padding).
  - **Z85 (ZeroMQ RFC 32)** (4B↔5B with 256-byte decode LUT, strict `u32` overflow check, zero-alloc
    slice APIs).
  - **Ascii85 / Adobe85** (`'z'` zero-block shortcut, ASCII whitespace skipping, `<~ ... ~>` framing
    validation, partial tail encoding/decoding, strict overflow checks).
- **Test Suite:**
  - 34 test suites porting all `bs58-rs` vectors, all BIP-173 & BIP-350 valid/invalid/SegWit vectors,
    `rust-bech32` GF(32) & error-correction vectors, Z85 RFC 32, Ascii85 Leviathan, Crockford, Z-Base32,
    verified `@budget(max_heap_allocs: 0)` zero-alloc proofs, and `std.Tape` property/fuzz suites
    including differential equivalence against a byte-by-byte Base58 reference.

<img src="https://github.com/xero/leviathan-crypto/raw/main/docs/logo.svg" alt="logo" width="120" align="left" margin="10">

### Leviathan Crypto Library Documentation Index

This index lists every documentation file in the `docs/` directory. Use it as your starting point for the API reference, architecture notes, benchmarks, and correctness audits.

> ### Table of Contents
> - [Getting Started](#getting-started)
> - [API Reference](#api-reference)
> - [Project Documentation](#project-documentation)
> - [Performance](#performance)
> - [Algorithm Correctness](#algorithm-correctness)

---

## Getting Started

| Document | Description |
|----------|-------------|
| [examples.md](./examples) | Code examples for every primitive |
| [cdn.md](./cdn) | Use leviathan-crypto directly from a CDN with no bundler |
| [exports.md](./exports) | Complete export reference: every class, function, and type |
| [init.md](./init) | `init()` API, `WasmSource`, subpath imports, tree-shaking |
| [loader.md](./loader) | WASM binary loading internals: `WasmSource` dispatch, `loadWasm()`, `compileWasm()` |

---

## API Reference

### Authenticated Encryption

| Module | Description |
|--------|-------------|
| [aead.md](./aead) | `Seal`, `SealStream`, `OpenStream`, `SealStreamPool`, `SerpentCipher`, `XChaCha20Cipher`, `KyberSuite` |

### Post-Quantum KEM

| Module | Description |
|--------|-------------|
| [kyber.md](./kyber) | `MlKem512`, `MlKem768`, `MlKem1024`, `KyberSuite`: ML-KEM key encapsulation (FIPS 203) |

### Post-Quantum Ratchet

| Module | Description |
|--------|-------------|
| [ratchet.md](./ratchet) | `ratchetInit`, `KDFChain`, `kemRatchetEncap`, `kemRatchetDecap`: Sparse Post-Quantum Ratchet KDF primitives (DR spec §5 + §7.2) |

### Serpent-256

| Module | Description |
|--------|-------------|
| [serpent.md](./serpent) | TypeScript API: `Serpent`, `SerpentCtr`, `SerpentCbc` |
| [asm_serpent.md](./asm_serpent) | WASM implementation: bitslice S-boxes, key schedule, CTR/CBC modes |

### XChaCha20 / Poly1305

| Module | Description |
|--------|-------------|
| [chacha20.md](./chacha20) | TypeScript API: `ChaCha20`, `Poly1305`, `ChaCha20Poly1305`, `XChaCha20Poly1305` |
| [asm_chacha.md](./asm_chacha) | WASM implementation: quarter-round, Poly1305 accumulator, HChaCha20 |

### SHA-2

| Module | Description |
|--------|-------------|
| [sha2.md](./sha2) | TypeScript API: `SHA256`, `SHA512`, `SHA384`, `HMAC_SHA256`, `HMAC_SHA384`, `HMAC_SHA512`, `HKDF_SHA256`, `HKDF_SHA512` |
| [asm_sha2.md](./asm_sha2) | WASM implementation: compression functions, HMAC inner/outer padding |

### SHA-3

| Module | Description |
|--------|-------------|
| [sha3.md](./sha3) | TypeScript API: `SHA3_224`, `SHA3_256`, `SHA3_384`, `SHA3_512`, `SHAKE128`, `SHAKE256` |
| [asm_sha3.md](./asm_sha3) | WASM implementation: Keccak permutation (1600-bit state), sponge construction |

### Fortuna CSPRNG

| Module | Description |
|--------|-------------|
| [fortuna.md](./fortuna) | `Fortuna`: CSPRNG with forward secrecy and 32 entropy pools |

### Utilities and Types

| Module | Description |
|--------|-------------|
| [utils.md](./utils) | `randomBytes`, `constantTimeEqual`, `wipe`, encoding helpers. No `init()` required |
| [types.md](./types) | TypeScript interfaces: `Hash`, `KeyedHash`, `Blockcipher`, `Streamcipher`, `AEAD` |

---

## Project Documentation

| Document | Description |
|----------|-------------|
| [architecture.md](./architecture) | Repository structure, build pipeline, module relationships, buffer layouts, and correctness contract |
| [test-suite.md](./test-suite) | Test suite structure, vector corpus, and gate discipline |
| [Security Policy](./security_policy) | Security posture and vulnerability disclosure details |
| [lexicon](./lexicon) | Glossary of cryptographic terms |
| [wasm.md](./wasm) | WebAssembly primer in the context of this library |
| [argon2id.md](./argon2id) | Passphrase-based encryption using Argon2id alongside leviathan primitives |
| [serpent_reference.md](./serpent_reference) | Serpent algorithm: S-boxes, linear transform, round structure, known attacks |
| [chacha_reference.md](./chacha_reference) | ChaCha20 algorithm: ARX, block function, Poly1305 MAC, HChaCha20 subkeys, XChaCha20-Poly1305 AEAD, known attacks |
| [branding.md](./branding) | Project artwork and branding materials |

---

## Performance

See the [benchmark index](./benchmarks) for full results across V8, SpiderMonkey, and JavaScriptCore.

| Document | Description |
|----------|-------------|
| [benchmarks.md](./benchmarks) | Benchmark index |
| [serpent_simd_bench.md](./serpent_simd_bench) | Serpent-256 CTR and CBC-decrypt: scalar vs 4-wide SIMD across V8, SpiderMonkey, and JSC |
| [chacha_simd_bench.md](./chacha_simd_bench) | ChaCha20 4-wide inter-block parallelism: scalar vs SIMD across all three engines. Includes documented negative result for intra-block approach |

---

## Algorithm Correctness

See the [audit index](./audits) for a summary of all reviews.

| Primitive | Description |
|-----------|-------------|
| [audits.md](./audits) | Audit index |
| [serpent_audit.md](./serpent_audit) | Correctness verification, side-channel analysis, cryptanalytic attack paper review |
| [chacha_audit.md](./chacha_audit) | XChaCha20-Poly1305 correctness, Poly1305 field arithmetic, HChaCha20 nonce extension |
| [sha2_audit.md](./sha2_audit) | SHA-256/512/384 correctness, HMAC and HKDF composition, constant verification |
| [sha3_audit.md](./sha3_audit) | Keccak permutation correctness, step verification, round constant derivation |
| [hmac_audit.md](./hmac_audit) | HMAC construction, key processing, RFC 4231 vector coverage |
| [hkdf_audit.md](./hkdf_audit) | HKDF extract-then-expand, info field domain separation, stream key derivation |
| [kyber_audit.md](./kyber_audit) | ML-KEM FIPS 203 correctness, NTT verification, FO transform CT analysis, ACVP validation |
| [stream_audit.md](./stream_audit) | Streaming AEAD composition, counter nonce binding, final-chunk detection, key wipe paths |
| [ratchet_audit.md](./ratchet_audit) | SPQR KDF primitives: HKDF parameter assignments, wipe coverage, counter encoding, direction slot alignment |

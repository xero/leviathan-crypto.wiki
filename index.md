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
| [development.md](./development) | Day-to-day developer workflow: build, test, lint commands and the iteration loop |
| [examples.md](./examples) | Code examples for every primitive |
| [cdn.md](./cdn) | Use leviathan-crypto directly from a CDN with no bundler |
| [exports.md](./exports) | Complete export reference: every class, function, and type |
| [init.md](./init) | `init()` API, `WasmSource`, subpath imports, tree-shaking |
| [loader.md](./loader) | WASM binary loading internals: `WasmSource` dispatch, `loadWasm()`, `compileWasm()` |
| [csp.md](./csp) | Content-Security-Policy: required directives, minimal policies, pool workers, per-engine differences |

---

## API Reference

### Authenticated Encryption

| Module | Description |
|--------|-------------|
| [aead.md](./aead) | `Seal`, `SealStream`, `OpenStream`, `SealStreamPool`, `SerpentCipher`, `XChaCha20Cipher`, `MlKemSuite` |
| [ciphersuite.md](./ciphersuite) | `CipherSuite` interface and the in-tree symmetric / hybrid cipher consts |

### Signatures

| Module | Description |
|--------|-------------|
| [signing.md](./signing) | `Sign`, `SignStream`, `VerifyStream`, envelope wire format, `SigningError` |
| [signaturesuite.md](./signaturesuite) | `SignatureSuite` interface plus the shipped suite catalog and reserved entries |

### Post-Quantum KEM

| Module | Description |
|--------|-------------|
| [mlkem.md](./mlkem) | `MlKem512`, `MlKem768`, `MlKem1024`, `MlKemSuite`: ML-KEM key encapsulation (FIPS 203) |
| [asm_mlkem.md](./asm_mlkem) | WASM implementation: polynomial arithmetic, SIMD NTT/invNTT, basemul in Z_q[X]/(X²-ζ), CBD sampling, compression, FO transform |

### Classical Signatures and Key Agreement

| Module | Description |
|--------|-------------|
| [ed25519.md](./ed25519) | `Ed25519`: classical Ed25519 signatures (RFC 8032), pure and Ed25519ph prehash modes |
| [x25519.md](./x25519) | `X25519`: Curve25519 Diffie-Hellman key agreement (RFC 7748) |
| [ecdsa-p256.md](./ecdsa-p256) | `EcdsaP256`, `EcdsaP256Suite`, `ecdsaSignatureToDer` / `ecdsaSignatureFromDer`: classical ECDSA signatures over NIST P-256 (FIPS 186-5 §6), hedged-by-default per `draft-irtf-cfrg-det-sigs-with-noise-05`, low-S enforced |
| [asm_curve25519.md](./asm_curve25519) | WASM implementation: field arithmetic, edwards25519, Montgomery ladder, scalar mod L, embedded SHA-512 |
| [asm_p256.md](./asm_p256) | p256 WASM implementation: GF(p256) field arithmetic, Renes-Costello-Batina 2016 complete addition, constant-time scalar mult, embedded SHA-256 + HMAC-SHA-256 for RFC 6979 K derivation |

### Post-Quantum Signatures

| Module | Description |
|--------|-------------|
| [mldsa.md](./mldsa) | `MlDsa44`, `MlDsa65`, `MlDsa87`: ML-DSA digital signatures (FIPS 204), pure mode and HashML-DSA |
| [asm_mldsa.md](./asm_mldsa) | WASM implementation: SIMD NTT over q=8380417, rejection sampling, Power2Round / Decompose / MakeHint / UseHint, HintBitPack/Unpack with §D.3 SUF-CMA checks, SampleInBall |
| [slhdsa.md](./slhdsa) | `SlhDsa128f`, `SlhDsa192f`, `SlhDsa256f`: SLH-DSA hash-based signatures (FIPS 205), pure mode and HashSLH-DSA |
| [asm_slhdsa.md](./asm_slhdsa) | WASM implementation: embedded Keccak permutation, F / H / T_ℓ / PRF / PRF_msg / H_msg tweakable hash family, 32-byte ADRS encoding, WOTS+ / FORS / XMSS / hypertree composition |

### Transparency Log

| Module | Description |
|--------|-------------|
| [merkle.md](./merkle) | `MerkleVerifier`, `MerkleLog`, `SignedLog`, `Sha256Tree`, `Blake3Tree`, `MemoryStorage`: append-only Merkle log substrate with inclusion / consistency proofs, signed tree heads, and the c2sp.org/tlog-cosignature wire format |

### Post-Quantum Ratchet

| Module | Description |
|--------|-------------|
| [ratchet.md](./ratchet) | `ratchetInit`, `KDFChain`, `kemRatchetEncap`, `kemRatchetDecap`: Sparse Post-Quantum Ratchet KDF primitives (DR spec §5 + §7.2) |

### AES (FIPS 197)

| Module | Description |
|--------|-------------|
| [aes.md](./aes) | TypeScript API: `AES`, `AESCbc`, `AESCtr`, `AESGCM`, `AESGCMSIV`, `AESGenerator`, `AESGCMSIVCipher` |
| [asm_aes.md](./asm_aes) | WASM implementation: bitsliced 8-block kernel, Canright tower-field S-box, CBC/CTR/GCM/GCM-SIV modes |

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

### Hashing

| Module | Description |
|--------|-------------|
| [hashing.md](./hashing) | Hashing landing page: overview, a choose-the-right-hash decision matrix, and cross-links across the SHA-2, SHA-3, and BLAKE3 families |

### SHA-2

| Module | Description |
|--------|-------------|
| [sha2.md](./sha2) | TypeScript API: `SHA256`, `SHA512`, `SHA384`, `HMAC_SHA256`, `HMAC_SHA384`, `HMAC_SHA512`, `HKDF_SHA256`, `HKDF_SHA512` |
| [asm_sha2.md](./asm_sha2) | WASM implementation: compression functions, HMAC inner/outer padding |

### SHA-3

| Module | Description |
|--------|-------------|
| [sha3.md](./sha3) | TypeScript API: `SHA3_224`, `SHA3_256`, `SHA3_384`, `SHA3_512`, `SHAKE128`, `SHAKE256`, plus streaming variants (`SHA3_256Stream`, `SHA3_512Stream`, `SHAKE128Stream`, `SHAKE256Stream`) |
| [kmac.md](./kmac) | TypeScript API: `CSHAKE128`, `CSHAKE256`, `KMAC128`, `KMAC256`, `KMACXOF128`, `KMACXOF256` (SP 800-185) |
| [asm_sha3.md](./asm_sha3) | WASM implementation: Keccak permutation (1600-bit state), sponge construction |

### BLAKE3

| Module | Description |
|--------|-------------|
| [blake3.md](./blake3) | TypeScript API: `BLAKE3`, `BLAKE3Stream`, `BLAKE3KeyedHash`, `BLAKE3KeyedHashStream`, `BLAKE3DeriveKey`, `BLAKE3DeriveKeyStream`, `BLAKE3OutputReader`, plus the `BLAKE3Hash` Fortuna HashFn const |
| [asm_blake3.md](./asm_blake3) | WASM implementation: v128-internal `compress` and lane-parallel `compress4` (BLAKE3 §5.3 SIMD), §2.4 chunk machine, §2.5 tree assembly + root finalize, §2.6 XOF squeeze, all three §2.3 modes |

### Fortuna CSPRNG

| Module | Description |
|--------|-------------|
| [fortuna.md](./fortuna) | `Fortuna`: CSPRNG with forward secrecy and 32 entropy pools |

### Utilities and Types

| Module | Description |
|--------|-------------|
| [utils.md](./utils) | `randomBytes`, `constantTimeEqual`, `wipe`, encoding helpers. No `init()` required |
| [asm_cte.md](./asm_cte) | WASM implementation: SIMD constant-time byte equality backing `constantTimeEqual`, plus the `@inline` source-level `ctEqual` imported by other AS modules. Lazy-loaded, no `init()` |
| [types.md](./types) | TypeScript interfaces: `Hash`, `KeyedHash`, `Blockcipher`, `Streamcipher`, `AEAD`, `Generator`, `HashFn`, `CipherSuite`, `SignatureSuite`, `StreamableSignatureSuite`, `PrehashAlgorithm` |

---

## Project Documentation

| Document | Description |
|----------|-------------|
| [architecture](./architecture) | Repository structure, build and CI, WASM modules, public API, test suite, and security posture |
| [asm_imports.md](./asm_imports) | Per-module AssemblyScript import dependency graphs |
| [test-suite.md](./test-suite) | Test suite structure, vector corpus, and gate discipline |
| [Security Policy](./security_policy) | Security posture and vulnerability disclosure details |
| [lexicon](./lexicon) | Glossary of cryptographic terms |
| [wasm.md](./wasm) | WebAssembly primer in the context of this library |
| [argon2id.md](./argon2id) | Passphrase-based encryption using Argon2id alongside leviathan primitives |
| [serpent_reference.md](./serpent_reference) | Serpent algorithm: S-boxes, linear transform, round structure, known attacks |
| [chacha_reference.md](./chacha_reference) | ChaCha20 algorithm: ARX, block function, Poly1305 MAC, HChaCha20 subkeys, XChaCha20-Poly1305 AEAD, known attacks |
| [aes_reference.md](./aes_reference) | AES algorithm: FIPS 197 cipher core, SP 800-38A/D modes (CBC, CTR, GCM), RFC 8452 GCM-SIV, known attacks |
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
| [blake3_audit.md](./blake3_audit) | BLAKE3 tree-mode correctness, compress / compress4 equivalence, flag bits, chunk machine, queue-per-level tree assembly, XOF snapshot integrity |
| [hmac_audit.md](./hmac_audit) | HMAC construction, key processing, RFC 4231 vector coverage |
| [hkdf_audit.md](./hkdf_audit) | HKDF extract-then-expand, info field domain separation, stream key derivation |
| [mlkem_audit.md](./mlkem_audit) | ML-KEM FIPS 203 correctness, NTT verification, FO transform CT analysis, ACVP validation |
| [mldsa_audit.md](./mldsa_audit) | ML-DSA FIPS 204 prehashed-input surface audit |
| [slhdsa_audit.md](./slhdsa_audit) | SLH-DSA FIPS 205 implementation audit, including PQ-only hybrid factory invariants |
| [ed25519_audit.md](./ed25519_audit) | Ed25519 RFC 8032 plus FIPS 186-5 strict verification, fault-injection defence, embedded SHA-512 integrity, dom2 prehash binding |
| [x25519_audit.md](./x25519_audit) | X25519 RFC 7748 clamping discipline, constant-time Montgomery ladder, TS-layer all-zero rejection |
| [ecdsa-p256_audit.md](./ecdsa-p256_audit) | ECDSA-P256 FIPS 186-5 strict verification, RFC 6979 deterministic-K gate, hedged-by-default posture, low-S enforcement, fault-injection defence, embedded SHA-256 / HMAC-SHA-256 integrity |
| [stream_audit.md](./stream_audit) | Streaming AEAD composition, counter nonce binding, final-chunk detection, key wipe paths |
| [ratchet_audit.md](./ratchet_audit) | SPQR KDF primitives: HKDF parameter assignments, wipe coverage, counter encoding, direction slot alignment |
| [vector_audit.md](./vector_audit) | Vector corpus audit: Tier 1-4 classification, the Rust verifier, SHA256SUMS pinning discipline, and CI integration |

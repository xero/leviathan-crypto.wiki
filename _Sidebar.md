## **Leviathan-Crypto Wiki**

<img src="https://github.com/xero/leviathan-crypto/raw/main/docs/logo.svg" alt="Leviathan logo" width="150">

## Getting Started
- [Examples](examples)
- [CDN Usage](cdn)
- [All Exports](exports)
- [`init()` API](init)
- [Subpath inits](init#initmodules-mode-opts--public-api-exported-from-root-barrel)
	- `serpentInit`, `sha2Init`, `sha3Init`, `chacha20Init`
- [WASM binary loading](loader)

## API Reference

### Symmetric Ciphers
- Serpent-256 [TypeScript](serpent) | [WASM](asm_serpent)
	- `SerpentSeal`, `SerpentStream`, `SerpentStreamPool`, `SerpentStreamSealer`, `SerpentStreamOpener`, `Serpent`, `SerpentCtr`, `SerpentCbc`
- ChaCha20 [TypeScript](chacha20) | [WASM](asm_chacha) | [Pool](chacha20_pool)
	- `ChaCha20`, `Poly1305`, `ChaCha20Poly1305`, `XChaCha20Poly1305`, `XChaCha20Poly1305Pool`

### Hashing
- SHA-2 [TypeScript](sha2) | [WASM](asm_sha2)
	- `SHA256`, `SHA512`, `SHA384`, `HMAC_SHA256`, `HMAC_SHA512`, `HMAC_SHA384`, `HKDF_SHA256`, `HKDF_SHA512`
- SHA-3 [TypeScript](sha3) | [WASM](asm_sha3)
	- `SHA3_224`, `SHA3_256`, `SHA3_384`, `SHA3_512`, `SHAKE128`, `SHAKE256`

### Utilities
- [Fortuna CSPRNG](fortuna)
- [Utils](utils)
	- Encoding helpers, `constantTimeEqual`, `wipe`, `randomBytes`
- [TypeScript interfaces](types)
	- `Hash`, `KeyedHash`, `Blockcipher`, `Streamcipher`, `AEAD`

## Auxiliary
- [Library Architecture](architecture)
- [Test suite & vector corpus](test-suite)
- [Security Policy](security_policy)
- [Serpent algorithm reference](serpent_reference)
- [Demos](https://github.com/xero/leviathan-demos)
- [WASM primer](wasm)
- [Argon2id](argon2id)
- [Project branding guide](branding)
- [Serpent SIMD benchmarks](serpent_simd_bench)
- [ChaCha20 SIMD benchmarks](chacha_simd_bench)

## Algorithm Correctness
- [Serpent-256 audit](serpent_audit)
- [XChaCha20-Poly1305 audit](chacha_audit)
- [SHA-2 / HMAC / HKDF audit](sha2_audit)
- [SHA-3 / Keccak audit](sha3_audit)
- [HMAC-SHA256 audit](hmac_audit)
- [HKDF-SHA256 audit](hkdf_audit)

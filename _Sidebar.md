## **Leviathan-Crypto Wiki**

<img src="https://github.com/xero/leviathan-crypto/raw/main/docs/logo.svg" alt="Leviathan logo" width="150">

## Getting Started
- [Examples](examples)
- [CDN Usage](cdn)
- [All Exports](exports)
- [`init()` API](init)
- [WASM binary loading](loader)

## Authenticated Encryption
- [Seal / SealStream / OpenStream / SealStreamPool](sealing)
	- `Seal`, `SealStream`, `OpenStream`, `SealStreamPool`
	- `SerpentCipher`, `XChaCha20Cipher`, `KyberSuite`

## Ciphers
- Serpent-256 [TypeScript](serpent) | [WASM](asm_serpent)
	- `Serpent`, `SerpentCtr`, `SerpentCbc`
- ChaCha20 [TypeScript](chacha20) | [WASM](asm_chacha)
	- `ChaCha20`, `Poly1305`, `ChaCha20Poly1305`, `XChaCha20Poly1305`

## Post-Quantum
- ML-KEM [TypeScript](kyber)
	- `MlKem512`, `MlKem768`, `MlKem1024`, `KyberSuite`

## Hashing
- SHA-2 [TypeScript](sha2) | [WASM](asm_sha2)
	- `SHA256`, `SHA512`, `SHA384`, `HMAC_SHA256`, `HMAC_SHA512`, `HMAC_SHA384`, `HKDF_SHA256`, `HKDF_SHA512`
- SHA-3 [TypeScript](sha3) | [WASM](asm_sha3)
	- `SHA3_224`, `SHA3_256`, `SHA3_384`, `SHA3_512`, `SHAKE128`, `SHAKE256`

## Utilities
- [Fortuna CSPRNG](fortuna)
- [Utils](utils)
	- `randomBytes`, `constantTimeEqual`, `wipe`, encoding helpers
- [TypeScript interfaces](types)
	- `Hash`, `KeyedHash`, `Blockcipher`, `Streamcipher`, `AEAD`

## Project
- [Library Architecture](architecture)
- [Test suite](test-suite)
- [Security Policy](security_policy)
- [WASM primer](wasm)
- [Argon2id](argon2id)
- [Serpent algorithm reference](serpent_reference)
- [Project branding](branding)
- [Demos](https://github.com/xero/leviathan-demos)
- [Cryptographic Audits](audits)
- [Benchmarks](benchmarks)

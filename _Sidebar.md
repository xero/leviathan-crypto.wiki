## **Leviathan-Crypto Wiki**

<img src="https://github.com/xero/leviathan-crypto/raw/main/docs/logo.svg" alt="Leviathan logo" width="150">

## Getting Started
- [Examples](examples)
- [CDN Usage](cdn)
- [All Exports](exports)
- [`init()` API](init)
- [WASM binary loading](loader)

## Authenticated Encryption
- [AEAD Tools](aead)
	- [Seal](sealing#seal), [SealStream](sealing#sealstream), [OpenStream](sealing#openstream), [SealStreamPool](sealing#sealstreampool)
- [CipherSuite](ciphersuite)
	- [SerpentCipher](ciphersuite#serpentcipher), [XChaCha20Cipher](ciphersuite#xchacha20cipher), [KyberSuite](ciphersuite#kybersuite)

## Ciphers
- Serpent-256 [TypeScript](serpent) | [WASM](asm_serpent)
	- `Serpent`, `SerpentCtr`, `SerpentCbc`
- ChaCha20 [TypeScript](chacha20) | [WASM](asm_chacha)
	- `ChaCha20`, `Poly1305`, `ChaCha20Poly1305`, `XChaCha20Poly1305`

## Post-Quantum
- ML-KEM [TypeScript](kyber) | [WASM](asm_kyber)
	- `MlKem512`, `MlKem768`, `MlKem1024`
- [Ratchet (SPQR)](ratchet)
	- `KDFChain`, `ratchetInit`, `kemRatchetEncap/Decap`, `RatchetKeypair`, `SkippedKeyStore`

## Hashing
- SHA-2 [TypeScript](sha2) | [WASM](asm_sha2)
	- `SHA256`, `SHA512`, `SHA384`, `HMAC_SHA256`, `HMAC_SHA512`, `HMAC_SHA384`, `HKDF_SHA256`, `HKDF_SHA512`
- SHA-3 [TypeScript](sha3) | [WASM](asm_sha3)
	- `SHA3_224`, `SHA3_256`, `SHA3_384`, `SHA3_512`, `SHAKE128`, `SHAKE256`

## Utilities
- [Fortuna CSPRNG](fortuna)
	- `Fortuna`, `SerpentGenerator`, `ChaCha20Generator`, `SHA256Hash`, `SHA3_256Hash`
- Utils [TypeScript](utils) | [WASM](asm_ct)
	- `constantTimeEqual`, `randomBytes`, `wipe`, encoding helpers
- [TypeScript interfaces](types)
	- `Hash`, `KeyedHash`, `Blockcipher`, `Streamcipher`, `AEAD`, `Generator`, `HashFn`

## Project
- [Library Architecture](architecture)
- [Lexicon](./lexicon)
- [Test suite](test-suite)
- [Demos](https://github.com/xero/leviathan-demos)
- [Cryptographic Audits](audits)
- [Benchmarks](benchmarks)
- [Security Policy](security_policy)
- [Project branding](branding)

## Reference
- [WASM primer](wasm)
- [Serpent256 algorithm](serpent_reference)
- [ChaCha20 algorithm](chacha_reference)
- [Argon2id integration](argon2id)

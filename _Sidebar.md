## **Leviathan-Crypto Wiki**

<img src="https://github.com/xero/leviathan-crypto/raw/main/docs/logo.svg" alt="Leviathan logo" width="150">

## API Reference

### Core
- [`init()` API](init)
- [Subpath inits](init#initmodules-mode-opts--public-api-exported-from-root-barrel)
	-`serpentInit`, `sha2Init`, `sha3Init`, `chacha20Init`
- [WASM binary loading](loader)

### Symmetric Ciphers
- Serpent-256 [TypeScript](serpent) | [WASM](./asm_serpent)
	- `SerpentSeal`, `SerpentStream`, `SerpentStreamPool`, `SerpentStreamSealer`, `SerpentStreamOpener`, `SerpentStreamEncoder`, `SerpentStreamDecoder`,  `Serpent`, `SerpentCtr`, `SerpentCbc`
- ChaCha20 [TypeScript](chacha20) | [WASM](./asm_chacha)
	-	`ChaCha20`, `Poly1305`, `ChaCha20Poly1305`, `XChaCha20Poly1305`

### Hashing
- SHA-2 [TypeScript](sha2) | [WASM](./asm_sha2)
	- `SHA256`, `SHA512`, `SHA384`, `HMAC_SHA256`, `HMAC_SHA512`, `HMAC_SHA384`, `HKDF_SHA256`, `HKDF_SHA512`
- SHA-3 [TypeScript](sha3) | [WASM](./asm_sha3)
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
- [Project branding guide](branding)
- [Serpent-256 security audit](serpent_audit)
- [Serpent algorithm reference](serpent_reference)
- [WASM primer](wasm)
- [Argon2id](argon2id)


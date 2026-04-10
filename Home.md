```
  ██     ▐█████ ██     ▐█▌  ▄█▌   ███▌ ▀███████▀▄██▌  ▐█▌  ███▌    ██▌   ▓▓
 ▐█▌     ▐█▌    ▓█     ▐█▌  ▓██  ▐█▌██    ▐█▌   ███   ██▌ ▐█▌██    ▓██   ██
 ██▌     ░███   ▐█▌    ██   ▀▀   ██ ▐█▌   ██   ▐██▌   █▓  ▓█ ▐█▌  ▐███▌  █▓
 ██      ██     ▐█▌    █▓  ▐██  ▐█▌  █▓   ██   ▐██▄▄ ▐█▌ ▐█▌  ██  ▐█▌██ ▐█▌
▐█▌     ▐█▌      ██   ▐█▌  ██   ██   ██  ▐█▌   ██▀▀████▌ ██   ██  ██ ▐█▌▐█▌
▐▒▌     ▐▒▌      ▐▒▌  ██   ▒█   ██▀▀▀██▌ ▐▒▌   ▒█    █▓░ ▒█▀▀▀██▌ ▒█  ██▐█
█▓ ▄▄▓█ █▓ ▄▄▓█   ▓▓ ▐▓▌  ▐▓▌  ▐█▌   ▐▒▌ █▓   ▐▓▌   ▐▓█ ▐▓▌   ▐▒▌▐▓▌  ▐███
▓██▀▀   ▓██▀▀      ▓█▓█   ▐█▌  ▐█▌   ▐▓▌ ▓█   ▐█▌   ▐█▓ ▐█▌   ▐▓▌▐█▌   ██▓
                    ▓█                               ▀▀        ▐█▌▌▌
```

# Leviathan Crypto Library

> [!NOTE]
> A zero-dependency WebAssembly cryptography library. Two ciphers, opposite philosophies, same security properties.

```bash
npm install leviathan-crypto
# or
bun add leviathan-crypto
```

No bundler is required. See [CDN usage](./cdn).

---

## AEAD

[`Seal`](./aead#api-reference), [`SealStream`](./aead#sealstream),
[`OpenStream`](./aead#openstream), and [`SealStreamPool`](./aead#sealstreampool)
are the primary API for authenticated encryption in leviathan-crypto.
They are cipher-agnostic: you pass a [`CipherSuite`](./ciphersuite) object
at construction and the implementation handles key derivation, nonce
management, and authentication for you.

**The classes form a natural progression:**
- [Seal](./aead#api-reference) handles data that fits in memory (>~66k).
- [SealStream](./aead#sealstream) and [OpenStream](./aead#openstream) handle
  data that arrives in chunks or is too large to buffer.
- [SealStreamPool](./aead#sealstreampool) parallelizes the chunked approach
  across Web Workers.

All four produce and consume the same [wire format](./aead#wire-format), so a
Seal blob can be opened by OpenStream and vice versa.

---

## Find the right tool

| **_I want to..._** | |
|---|---|
| Encrypt data | [`Seal`](./aead#seal) with [`SerpentCipher`](./serpent#serpentcipher) or [`XChaCha20Cipher`](./chacha20#xchacha20cipher) |
| Encrypt a stream or large file | [`SealStream`](./aead#sealstream) to encrypt, [`OpenStream`](./aead#openstream) to decrypt |
| Encrypt in parallel | [`SealStreamPool`](./aead#sealstreampool) distributes chunks across Web Workers |
| Add post-quantum security | [`KyberSuite`](./kyber#kybersuite) wraps [`MlKem512`](./kyber#parameter-sets), [`MlKem768`](./kyber#parameter-sets), or [`MlKem1024`](./kyber#parameter-sets) with any cipher suite |
| Hash data | [`SHA256`](./sha2#sha256), [`SHA384`](./sha2#sha384), [`SHA512`](./sha2#sha512), [`SHA3_256`](./sha3#sha3_256), [`SHA3_512`](./sha3#sha3_512), [`SHAKE256`](./sha3#shake256) ... |
| Authenticate a message | [`HMAC_SHA256`](./sha2#hmac_sha256), [`HMAC_SHA384`](./sha2#hmac_sha384), or [`HMAC_SHA512`](./sha2#hmac_sha512) |
| Derive keys | [`HKDF_SHA256`](./sha2#hkdf_sha256) or [`HKDF_SHA512`](./sha2#hkdf_sha512) |
| Generate random bytes | [`Fortuna`](./fortuna#api-reference) for forward-secret generation, [`randomBytes`](./utils#randombytes) for one-off use |
| Compare secrets safely | [`constantTimeEqual`](./utils#constanttimeequal) uses a WASM SIMD path to prevent timing attacks |
| Work with bytes | [`hexToBytes`](./utils#hextobytes), [`bytesToHex`](./utils#bytestohex), [`wipe`](./utils#wipe), [`xor`](./utils#xor), [`concat`](./utils#concat) ... |

*For raw primitives, low-level cipher access, and ASM internals see the [full API reference](./index).*

> [!TIP]
> New to crypto? We have a lot of technical jargon. Checkout the [lexicon](./lexicon)
> if you need a glossary of cryptographic terminology.

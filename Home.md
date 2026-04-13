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
bun add leviathan-crypto
# or
npm install leviathan-crypto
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

---

## Demos

We maintain demo applications for the library at [https://github.com/xero/leviathan-demos](https://github.com/xero/leviathan-demos)

**`web`** [ [demo](https://leviathan.3xi.club/web) · [source](https://github.com/xero/leviathan-demos/tree/main/web) · [readme](https://github.com/xero/leviathan-demos/blob/main/web/README.md) ]

A self-contained browser encryption tool in a single HTML file. Encrypt text or
files with Serpent-256-CBC and Argon2id key derivation, then share the armored
output. No server, no install, no network connection after initial load. The
code is written to be read. The Encrypt-then-MAC construction, HMAC input, and
Argon2id parameters are all intentional examples worth studying.

**`chat`** [ [demo](https://leviathan.3xi.club/chat) · [source](https://github.com/xero/leviathan-demos/tree/main/chat) · [readme](https://github.com/xero/leviathan-demos/blob/main/chat/README.md) ]

End-to-end encrypted chat over X25519 key exchange and XChaCha20-Poly1305
message encryption. The relay server is a dumb WebSocket pipe that never sees
plaintext. Messages carry sequence numbers so the protocol detects and rejects
replayed messages. The demo deconstructs the protocol step by step with visual
feedback for injection and replay attacks.

**`cli`** [ [npm](https://www.npmjs.com/package/lvthn) · [source](https://github.com/xero/leviathan-demos/tree/main/cli) · [readme](https://github.com/xero/leviathan-demos/blob/main/cli/README.md) ]

Command-line file encryption tool supporting both Serpent-256 and
XChaCha20-Poly1305 via `--cipher`. A single keyfile works with both ciphers.
The header byte determines decryption automatically. Chunks distribute across a
worker pool sized to `hardwareConcurrency`. Each worker owns an isolated WASM
instance with no shared memory. The tool can export it's own interactive
competitions for a variety of shells.

```sh
bun add -g lvthn # or npm i -g lvthn
lvthn keygen --armor -o my.key
cat secret.txt | lvthn encrypt -k my.key --armor > secret.enc
```

**`kyber`** [ [demo](https://leviathan.3xi.club/kyber) · [source](https://github.com/xero/leviathan-demos/tree/main/kyber) · [readme](https://github.com/xero/leviathan-demos/blob/main/kyber/README.md) ]

Post-quantum cryptography demo simulating a complete ML-KEM key encapsulation
ceremony between two browser-side clients. A live wire at the top of the page
logs every value that crosses the channel; importantly, the shared secret never
appears in the wire. After the ceremony completes, both sides independently
derive a symmetric key using HKDF-SHA256 and exchange messages encrypted with
XChaCha20-Poly1305. Each wire frame is expandable, revealing the raw nonce,
ciphertext, Poly1305 tag, and AAD.

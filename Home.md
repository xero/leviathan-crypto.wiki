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

A zero-dependency WebAssembly cryptography library for TypeScript, featuring
the paranoia of Serpent-256 and the elegance of XChaCha20-Poly1305, with
SHA-2/3, HMAC, HKDF, and Fortuna CSPRNG included. All cryptographic computation
runs in WASM, outside the JavaScript JIT, behind a strictly typed API built on
vector-verified primitives.

---

## Install
```bash
npm install leviathan-crypto
# or
bun add leviathan-crypto
```

No bundler? Load directly from a CDN. See: [CDN usage](cdn).

## Quick Start
```typescript
import { init, SerpentSeal, randomBytes } from 'leviathan-crypto'

await init(['serpent', 'sha2'])

const key        = randomBytes(64)
const seal       = new SerpentSeal()
const ciphertext = seal.encrypt(key, plaintext)
const decrypted  = seal.decrypt(key, ciphertext)  // throws on tamper

seal.dispose()
```

See [examples](examples) for streaming, chunking, hashing, key derivation, and both ciphers.

## Demos

| Name | Link | Code | Docs | Description |
| ---- | ---- | ---- | ---- | ----------- |
| **`lvthn-web`**  | [▼](https://leviathan.3xi.club/web)      | [🛈](https://github.com/xero/leviathan-demos/tree/main/lvthn-web)  | [¶](https://github.com/xero/leviathan-demos/blob/main/lvthn-web/README.md)  | Encrypt text or files using Serpent-256-CBC and Argon2id key derivation from a single local HTML file, with armored output. No server, installation, or network connection required after initial load. |
| **`lvthn-chat`** | [▼](https://leviathan.3xi.club/chat)     | [🛈](https://github.com/xero/leviathan-demos/tree/main/lvthn-chat) | [¶](https://github.com/xero/leviathan-demos/blob/main/lvthn-chat/README.md) | End-to-end encrypted chat over X25519 key exchange and XChaCha20-Poly1305. Relay server functions as a dumb WebSocket pipe and never sees plaintexts. |
| **`lvthn-cli`**  | [▼](https://www.npmjs.com/package/lvthn) | [🛈](https://github.com/xero/leviathan-demos/tree/main/lvthn-cli)  | [¶](https://github.com/xero/leviathan-demos/blob/main/lvthn-cli/README.md)  | File encryption CLI supporting both Serpent-256 and XChaCha20-Poly1305 via `--cipher`. Keyfiles are compatible across both ciphers; the header byte determines decryption automatically. |

## [Full Documentation Index](index)

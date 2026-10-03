# AES

`#include <certpp/crypto/syms/aes.hpp>` --- `certpp::crypto` --- implements `ISymmetric`

AES (FIPS-197), with keys of 128/192/256 bits. The ISymmetricContext createContext()
returns operates in CBC mode -- the only mode this library's ISymmetric block ciphers
implement; its iv() must be exactly 16 bytes (sizeOfBlock() once a key is bound) before
createEncrypter()/createDecrypter() will succeed.

Padding is PKCS#7 (RFC 5652 6.3) unless the context's padding() is set to ESYMPAD_NONE,
which gives unpadded CBC for a caller whose payload is already block-aligned and carries
its own padding (IKEv2, RFC 7296 3.14).

AES-GCM is not reachable from here: an AEAD takes additional authenticated data and
produces a tag, neither of which this interface has anywhere to put. See
`crypto/aeads/aesgcm.hpp` (CAesGcm) for it.

## Methods

### `AES()`

Constructs an AES algorithm instance; keySizes() accepts 128/192/256-bit keys.

### `ERetCode generateKey(ISymmetricKeyPtr& out, const SKeySizeSpec& keySize) const override`

### `ISymmetricKeyPtr createKey(const SReadOnlyByteSpan& keyData) const override`

### `ERetCode generateIV(const ISymmetricKeyPtr& key, CBuffer& out) const override`

### `ISymmetricContextPtr createContext(const ISymmetricKeyPtr& key) const override`

## Example

Encrypts one message with AES-256-CBC and hands back the fresh per-message IV: transform() emits whole blocks as they complete, transformFinal() appends the PKCS#7 pad block, and the ciphertext's real length is the sum of those two narrowed output spans rather than the capacity passed in. CBC is confidentiality and nothing else -- no part of this detects a modified ciphertext, so anything that crosses a wire wants CAesGcm instead.

```cpp
// given: const SReadOnlyByteSpan& plaintext, CBuffer& iv, TArray<uint8_t>& ciphertext
ISymmetricPtr aes = ISymmetric::builtIn(ESYM_AES);

ISymmetricKeyPtr key;
if (aes->generateKey(key, SKeySizeSpec(256)) != ERET_OK ||
    aes->generateIV(key, iv) != ERET_OK) {
    return;
}

ISymmetricContextPtr ctx = aes->createContext(key);
ctx->key(key, iv); // --> binds both: a context with no IV refuses to make a transformer.

ISymmetricTransformerPtr enc;
if (ctx->createEncrypter(enc) != ERET_OK) {
    return; // --> ERET_KEY_PARAM unless the IV is exactly sizeOfBlock() == 16 bytes.
}

ciphertext.resize(plaintext.size + 16); // --> PKCS#7 adds 1..16 bytes, never 0.
SByteSpan body(ciphertext.begin(), ciphertext.size());
if (enc->transform(plaintext, body) != ERET_OK) {
    return;
}

SByteSpan pad(ciphertext.begin() + body.size, ciphertext.size() - body.size);
if (enc->transformFinal(pad) != ERET_OK) {
    return;
}

ciphertext.resize(body.size + pad.size);
```

---

*Reference generated from [`certpp/crypto/syms/aes.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/syms/aes.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

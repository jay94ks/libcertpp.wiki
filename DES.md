# DES

`#include <certpp/crypto/syms/des.hpp>` --- `certpp::crypto` --- implements `ISymmetric`

DES (FIPS 46-3), with a 64-bit key (56 effective bits; the 8 parity bits are accepted but
not checked). Provided for interoperating with legacy systems -- its 56-bit effective
security level is far below what any new design should use; see TripleDES or AES instead.
The ISymmetricContext createContext() returns operates in CBC mode with PKCS#7 padding
(RFC 5652 6.3); its iv() must be exactly 8 bytes (sizeOfBlock() once a key is bound) before
createEncrypter()/createDecrypter() will succeed.

## Methods

### `DES()`

Constructs a DES algorithm instance; keySizes() accepts only a 64-bit key.

### `ERetCode generateKey(ISymmetricKeyPtr& out, const SKeySizeSpec& keySize) const override`

### `ISymmetricKeyPtr createKey(const SReadOnlyByteSpan& keyData) const override`

### `ERetCode generateIV(const ISymmetricKeyPtr& key, CBuffer& out) const override`

### `ISymmetricContextPtr createContext(const ISymmetricKeyPtr& key) const override`

## Example

Decrypts a CBC blob from a legacy system, which is the only reason to reach for DES at all: 56 effective key bits is not a security level any more, and new work uses AES. Its block and IV are 8 bytes rather than AES's 16, and a wrong-length IV is refused by createDecrypter() rather than quietly truncated.

```cpp
// given: const SReadOnlyByteSpan& keyBytes, const SReadOnlyByteSpan& iv, const SReadOnlyByteSpan& ciphertext, TArray<uint8_t>& plaintext
ISymmetricPtr des = ISymmetric::builtIn(ESYM_DES);

ISymmetricKeyPtr key = des->createKey(keyBytes);
if (!key) {
    return; // --> keyBytes must be exactly 8 bytes; its parity bits are never checked.
}

ISymmetricContextPtr ctx = des->createContext(key);
ctx->key(key, CBuffer(iv.data, iv.size));

ISymmetricTransformerPtr dec;
if (ctx->createDecrypter(dec) != ERET_OK) {
    return; // --> ERET_KEY_PARAM unless the IV is exactly 8 bytes.
}

plaintext.resize(ciphertext.size); // --> stripping padding only ever shortens it.
SByteSpan body(plaintext.begin(), plaintext.size());
if (dec->transform(ciphertext, body) != ERET_OK) {
    return;
}

// transformFinal() is where the PKCS#7 padding is checked and stripped, so it is where a
// wrong key usually first shows up. "Usually" is the point: CBC carries no integrity check,
// and a padding failure is not one.
SByteSpan tail(plaintext.begin() + body.size, plaintext.size() - body.size);
if (dec->transformFinal(tail) != ERET_OK) {
    return;
}

plaintext.resize(body.size + tail.size);
```

---

*Reference generated from [`certpp/crypto/syms/des.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/syms/des.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

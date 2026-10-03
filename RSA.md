# RSA

`#include <certpp/crypto/asyms/rsa.hpp>` --- `certpp::crypto` --- implements `IAsymmetric`

RSA (RFC 8017 / PKCS#1 v1.5). Keys serialize as PKCS#1 DER (RSAPublicKey/RSAPrivateKey,
two-prime form only). sign()/verify() use EMSA-PKCS1-v1_5, wrapping the digest in a
DigestInfo whose hash AlgorithmIdentifier is inferred from the digest's byte length (16 =
MD5, 20 = SHA-1, 32 = SHA-256, 48 = SHA-384, 64 = SHA-512 -- every hasher this library
ships, and the only digest lengths sign()/verify() accept), since IAsymmetricContext::
sign()/verify() aren't told which hash produced the digest. createEncrypter()/
createDecrypter() use RSAES-PKCS1-v1_5 padding.

## Methods

### `RSA()`

Constructs an RSA algorithm instance; keySizes() accepts 512-8192 bit moduli, in
8-bit steps.

### `ERetCode generateKeyPair(SKeySize keySize, SKeyPair& out) override`

### `ERetCode checkPrivateKey(const IPrivateKeyPtr& key) const override`

### `IPublicKeyPtr createPublicKey(const SReadOnlyByteSpan& keyData) const override`

### `IPrivateKeyPtr createPrivateKey(const SReadOnlyByteSpan& keyData) const override`

### `IAsymmetricContextPtr createContext() const override`

## Example

Signs a SHA-256 digest with EMSA-PKCS1-v1_5. The hash identifier that goes into the DigestInfo is inferred from the digest's *length*, never passed in, so only the five lengths this library ships hashers for are accepted -- a truncated or non-standard digest is rejected rather than signed under the wrong AlgorithmIdentifier.

```cpp
// given: const SReadOnlyByteSpan& sha256Digest
RSA rsa;

SKeyPair pair;
if (rsa.generateKeyPair(SKeySize(2048), pair) != ERET_OK) {
    return;         // keySizes() runs 512-8192 in 8-bit steps
}

IAsymmetricContextPtr ctx = rsa.createContext();
ctx->keyPair(pair);

uint8_t buf[1024];
SByteSpan signature(buf, sizeof(buf));
if (ctx->sign(sha256Digest, signature) != ERET_OK) {
    return;
}

// signature.size is the modulus width, 256 bytes here -- not sizeof(buf).
IAsymmetricContextPtr verifier = rsa.createContext();
verifier->keyPair(pair.publicKey, nullptr);
if (verifier->verify(sha256Digest, SReadOnlyByteSpan(signature.data, signature.size))
    != ERET_OK) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/asyms/rsa.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/asyms/rsa.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

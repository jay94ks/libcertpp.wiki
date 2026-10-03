# IAsymmetricContext

`#include <certpp/crypto/asym.hpp>` --- `certpp::crypto`

Interface for an asymmetric algorithm's operations, bound to a key pair via keyPair().
Produced by IAsymmetric::createContext(), never constructed directly. sign()/verify() and
createEncrypter()/createDecrypter() act on whichever bound key they need (signing/
decrypting: private; verifying/encrypting: public) rather than taking one as a parameter.

## Methods

### `IAsymmetricContext()`

Default constructor.

### `virtual ~IAsymmetricContext() = default`

Virtual destructor.

### `inline void reset()`

Discards any bound key material.

### `inline void keyPair(const SKeyPair& keyPair)`

Binds a key pair to this context.

- **`keyPair`** --- The key pair to bind.

### `inline void keyPair(const IPublicKeyPtr& publicKey, const IPrivateKeyPtr& privateKey)`

Binds a public and/or private key individually, rather than as a matched SKeyPair
(e.g. a public key with no corresponding private key, to verify someone else's
signature).

- **`publicKey`** --- The public key to bind.
- **`privateKey`** --- The private key to bind.

### `inline size_t sizeOfSign() const`

**Returns:** The largest signature this context's bound private key can produce -- a buffer size, not a length. An ECDSA signature is DER and so varies in length between signatures over the same key; sign() narrows its output span to the real length, and that narrowed size is what a caller must carry forward.

### `inline size_t sizeOfDigest() const`

**Returns:** The size of the message digest expected by this context's bound private key.

### `virtual ERetCode sign(const SReadOnlyByteSpan& digest, SByteSpan& out)`

Signs a message digest with the bound private key. Not every algorithm supports
signing; the default implementation reports ERET_NOTSUP.

- **`digest`** --- The message digest to sign, normally produced by an IHasher.
- **`out`** --- The destination array to receive the signature.

**Returns:** ERET_OK on success; ERET_NOTSUP if unsupported; another ERetCode otherwise.

### `inline ERetCode sign(const COctet& digest, SByteSpan& out)`

Signs a message digest with the bound private key.

- **`digest`** --- The message digest to sign, normally produced by an IHasher.
- **`out`** --- The destination array to receive the signature.

**Returns:** ERET_OK on success; ERET_NOTSUP if unsupported; another ERetCode otherwise.

### `virtual ERetCode verify(const SReadOnlyByteSpan& digest, const SReadOnlyByteSpan& signature)`

Verifies a signature over a message digest with the bound public key. Not every
algorithm supports verification; the default implementation reports ERET_NOTSUP.

- **`digest`** --- The message digest that was signed, normally produced by an IHasher.
- **`signature`** --- The signature to verify.

**Returns:** ERET_OK if signature is valid; ERET_NOTSUP if unsupported; another ERetCode otherwise (e.g. the signature doesn't match).

### `inline ERetCode verify(const COctet& digest, const COctet& signature)`

Verifies a signature over a message digest with the bound public key.

- **`digest`** --- The message digest that was signed, normally produced by an IHasher.
- **`signature`** --- The signature to verify.

**Returns:** ERET_OK if signature is valid; ERET_NOTSUP if unsupported; another ERetCode otherwise (e.g. the signature doesn't match).

### `virtual ERetCode signPss( const SReadOnlyByteSpan& digest, EHashers hashAlg, size_t saltLen, SByteSpan& out )`

Signs a message digest with the bound private key using RSASSA-PSS (RFC 8017 9.1)
instead of EMSA-PKCS1-v1_5 -- an algorithm-specific capability, not every algorithm
supports it (only RSA does); the default implementation reports ERET_NOTSUP.

- **`digest`** --- The message digest to sign, whose length must equal hashAlg's own digest length (the digest hashAlg would itself produce).
- **`hashAlg`** --- The hash algorithm digest was produced with -- also used for PSS's own MGF1 mask generation and encoded into the signature's AlgorithmIdentifier parameters.
- **`saltLen`** --- The length, in bytes, of the random salt to embed in the PSS encoding.
- **`out`** --- The destination array to receive the signature.

**Returns:** ERET_OK on success; ERET_NOTSUP if unsupported; another ERetCode otherwise.

### `virtual ERetCode verifyPss( const SReadOnlyByteSpan& digest, EHashers hashAlg, size_t saltLen, const SReadOnlyByteSpan& signature )`

Verifies an RSASSA-PSS signature (RFC 8017 9.1) over a message digest with the bound
public key. Not every algorithm supports it (only RSA does); the default
implementation reports ERET_NOTSUP.

- **`digest`** --- The message digest that was signed, whose length must equal hashAlg's own digest length.
- **`hashAlg`** --- The hash algorithm digest was produced with, and PSS was signed with.
- **`saltLen`** --- The length, in bytes, of the random salt embedded in the PSS encoding.
- **`signature`** --- The signature to verify.

**Returns:** ERET_OK if signature is valid; ERET_NOTSUP if unsupported; another ERetCode otherwise (e.g. the signature doesn't match).

### `virtual ERetCode deriveSharedSecret(const IPublicKeyPtr& peerPublicKey, SByteSpan& out)`

Derives a shared secret from this context's bound private key and a peer's public
key (Diffie-Hellman-style key agreement). Not every algorithm supports key agreement;
the default implementation reports ERET_NOTSUP.

- **`peerPublicKey`** --- The other party's public key.
- **`out`** --- The destination array to receive the shared secret.

**Returns:** ERET_OK on success; ERET_NOTSUP if unsupported; another ERetCode otherwise.

### `virtual ERetCode createEncrypter(IAsymmetricTransformerPtr& out) = 0`

Creates a transformer for encrypting with the bound public key. Not every algorithm
supports encryption; an implementation that doesn't should report ERET_NOTSUP.

- **`out`** --- Receives the new encrypter, bound to the same key material as this context.

**Returns:** ERET_OK on success; ERET_NOTSUP if unsupported; another ERetCode otherwise.

### `virtual ERetCode createDecrypter(IAsymmetricTransformerPtr& out) = 0`

Creates a transformer for decrypting with the bound private key. Not every algorithm
supports decryption; an implementation that doesn't should report ERET_NOTSUP.

- **`out`** --- Receives the new decrypter, bound to the same key material as this context.

**Returns:** ERET_OK on success; ERET_NOTSUP if unsupported; another ERetCode otherwise.

## Example

Binds a key pair to a context and signs a digest. sizeOfSign() is the capacity to allocate and the signature's real length is the output span's narrowed .size afterwards; a sizeOfDigest() of 0 means the algorithm hashes internally and wants the message, not a digest.

```cpp
// given: const crypto::IAsymmetricPtr& algo, const crypto::SKeyPair& pair, const SReadOnlyByteSpan& digest
crypto::IAsymmetricContextPtr ctx = algo->createContext();
ctx->keyPair(pair);

if (ctx->sizeOfSign() == 0) {
    return; // nothing usable was bound
}

TArray<uint8_t> signature;
signature.resize(ctx->sizeOfSign());

SByteSpan out(signature.begin(), signature.size());
if (ctx->sign(digest, out) != ERET_OK) {
    return; // ERET_NOTSUP for an agreement-only algorithm such as X25519
}

signature.resize(out.size);
if (ctx->verify(digest, SReadOnlyByteSpan(signature.begin(), signature.size())) != ERET_OK) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/asym.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/asym.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# IKemContext

`#include <certpp/crypto/kem.hpp>` --- `certpp::crypto`

Interface for a KEM algorithm's operations, bound to a key pair (or a lone public/private
half) via keyPair(). Produced by IKem::createContext(), never constructed directly.
encapsulate()/decapsulate() act on whichever bound key they need, the same way
IAsymmetricContext::sign()/verify() do rather than taking one as a parameter:
encapsulate() needs the peer's public key (bind it via keyPair(peerPublicKey, nullptr),
the same pattern IAsymmetricContext's own doc comment describes for verify()-only use);
decapsulate() needs this side's private key.

## Methods

### `IKemContext()`

Default constructor.

### `virtual ~IKemContext() = default`

Virtual destructor.

### `inline void reset()`

Discards any bound key material.

### `inline void keyPair(const SKemKeyPair& keyPair)`

Binds a key pair to this context.

- **`keyPair`** --- The key pair to bind.

### `inline void keyPair(const IKemPublicKeyPtr& publicKey, const IKemPrivateKeyPtr& privateKey)`

Binds a public and/or private key individually, rather than as a matched SKemKeyPair
(e.g. a peer's public key with no corresponding private key, to encapsulate to them).

- **`publicKey`** --- The public key to bind.
- **`privateKey`** --- The private key to bind.

### `inline size_t sizeOfCiphertext() const`

**Returns:** The size, in bytes, of the ciphertext encapsulate() produces for this context's bound key.

### `inline size_t sizeOfSharedSecret() const`

**Returns:** The size, in bytes, of the shared secret encapsulate()/decapsulate() produce for this context's bound key.

### `virtual ERetCode encapsulate(SByteSpan& ciphertext, SByteSpan& sharedSecret) = 0`

Encapsulates a fresh shared secret to this context's bound public key: generates a
random shared secret and the ciphertext that only the matching private key can recover
it from, writing both out. The shared secret is produced by this call, not chosen by
the caller -- there is no plaintext to supply, unlike IAsymmetricTransformer's
encrypt().

- **`ciphertext`** --- The destination buffer to receive the ciphertext (at least sizeOfCiphertext() bytes); truncated to the number of bytes actually written.
- **`sharedSecret`** --- The destination buffer to receive the shared secret (at least sizeOfSharedSecret() bytes); truncated to the number of bytes actually written.

**Returns:** ERET_OK on success; ERET_KEY_EMPTY if no public key is bound; another ERetCode describing any other failure.

### `virtual ERetCode decapsulate(const SReadOnlyByteSpan& ciphertext, SByteSpan& sharedSecret) = 0`

Recovers the shared secret that was encapsulated to this context's bound private
key's matching public key. Nothing about the encapsulating side is remembered here --
the result is a function of the ciphertext and the bound private key, which is why a
receiver can decapsulate a ciphertext produced by a peer it has never spoken to.
An invalid/corrupted ciphertext must not be observably
distinguishable (in timing or in the returned ERetCode) from a valid one that simply
decapsulates to a different secret -- see docs/pqc-review.md's "What's genuinely hard"
section on the Fujisaki-Okamoto implicit-rejection requirement this implies for any
concrete IKemContext implementation.

- **`ciphertext`** --- The ciphertext produced by the peer's encapsulate() call.
- **`sharedSecret`** --- The destination buffer to receive the shared secret (at least sizeOfSharedSecret() bytes); truncated to the number of bytes actually written.

**Returns:** ERET_OK on success; ERET_KEY_EMPTY if no private key is bound; another ERetCode describing any other failure.

## Example

Encapsulates a fresh secret to a peer's public key. The secret is produced by the call, not chosen by you, and the sizes are reported only once a key is bound -- so bind first, then allocate.

```cpp
// given: const crypto::IKemPtr& kem, const crypto::IKemPublicKeyPtr& peer
crypto::IKemContextPtr ctx = kem->createContext();
ctx->keyPair(peer, nullptr);

if (ctx->sizeOfCiphertext() == 0) {
    return; // nothing bound; encapsulate() would answer ERET_KEY_EMPTY
}

TArray<uint8_t> ciphertext;
TArray<uint8_t> secret;
ciphertext.resize(ctx->sizeOfCiphertext());
secret.resize(ctx->sizeOfSharedSecret());

SByteSpan ciphertextOut(ciphertext.begin(), ciphertext.size());
SByteSpan secretOut(secret.begin(), secret.size());
if (ctx->encapsulate(ciphertextOut, secretOut) != ERET_OK) {
    return;
}

// Both spans are narrowed to what was written. Feed secretOut to a KDF, send ciphertextOut.
CSecure::zero(secretOut);
```

---

*Reference generated from [`certpp/crypto/kem.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/kem.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

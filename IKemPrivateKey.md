# IKemPrivateKey

`#include <certpp/crypto/keys.hpp>` --- `certpp::crypto` --- implements `IKemKeyBase`

A KEM algorithm's private (decapsulation) key. Produced by IKem::createPrivateKey() or
SKemKeyPair::privateKey; never constructed directly.

## Methods

### `virtual ~IKemPrivateKey() = default`

Virtual destructor.

### `virtual IKemPublicKeyPtr publicKey() const = 0`

**Returns:** This key's corresponding public key.

## Example

Recovers the shared secret from a peer's ciphertext. A corrupted ciphertext is not reported: implicit rejection means it decapsulates to a *different* secret instead, so the problem surfaces later, when the key derived from it fails to authenticate anything.

```cpp
// given: const crypto::IKemPtr& kem, const crypto::IKemPrivateKeyPtr& key, const SReadOnlyByteSpan& ciphertext
crypto::IKemContextPtr ctx = kem->createContext();
ctx->keyPair(key->publicKey(), key);

if (ctx->sizeOfSharedSecret() == 0) {
    return;
}

TArray<uint8_t> secret;
secret.resize(ctx->sizeOfSharedSecret());

SByteSpan secretOut(secret.begin(), secret.size());
if (ctx->decapsulate(ciphertext, secretOut) != ERET_OK) {
    return; // ERET_KEY_EMPTY, or a ciphertext of the wrong length
}

// ... derive transport keys from secretOut, then clear it.
CSecure::zero(secretOut);
```

---

*Reference generated from [`certpp/crypto/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/keys.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# IPublicKey

`#include <certpp/crypto/keys.hpp>` --- `certpp::crypto` --- implements `IAsymmetricKeyBase`

An asymmetric algorithm's public key. Produced by IAsymmetric::createPublicKey() or
SKeyPair::publicKey; never constructed directly.

## Methods

### `virtual ~IPublicKey() = default`

Virtual destructor.

## Example

Parses a peer's public key material and binds it on its own. keyPair(publicKey, nullptr) is how you verify someone else's signature: there is no private half to supply, and the two-argument overload exists precisely so you do not have to fake one.

```cpp
// given: const crypto::IAsymmetricPtr& algo, const SReadOnlyByteSpan& keyData, const SReadOnlyByteSpan& digest, const SReadOnlyByteSpan& signature
crypto::IPublicKeyPtr peer = algo->createPublicKey(keyData);
if (!peer) {
    return; // keyData was not a valid encoding for this algorithm
}

crypto::IAsymmetricContextPtr ctx = algo->createContext();
ctx->keyPair(peer, nullptr);

if (ctx->verify(digest, signature) != ERET_OK) {
    return; // the signature does not match, or verification is unsupported
}
```

---

*Reference generated from [`certpp/crypto/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/keys.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

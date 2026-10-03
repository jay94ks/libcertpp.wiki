# IKemPublicKey

`#include <certpp/crypto/keys.hpp>` --- `certpp::crypto` --- implements `IKemKeyBase`

A KEM algorithm's public (encapsulation) key. Produced by IKem::createPublicKey() or
SKemKeyPair::publicKey; never constructed directly.

## Methods

### `virtual ~IKemPublicKey() = default`

Virtual destructor.

## Example

Serializes an encapsulation key to hand to a peer, and parses the one they sent back. createPublicKey() returns null rather than a half-built key when the encoding is wrong, so the null check is the whole error report you get.

```cpp
// given: const crypto::IKemPtr& kem, const crypto::IKemPublicKeyPtr& own, const SReadOnlyByteSpan& peerKeyData
COctet encoded;
if (own->serialize(encoded) != ERET_OK) {
    return;
}

// ... send encoded, receive theirs.
crypto::IKemPublicKeyPtr peer = kem->createPublicKey(peerKeyData);
if (!peer || peer->algorithm() != own->algorithm()) {
    return; // a mismatched parameter set is not interoperable
}

crypto::IKemContextPtr ctx = kem->createContext();
ctx->keyPair(peer, nullptr);
```

---

*Reference generated from [`certpp/crypto/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/keys.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

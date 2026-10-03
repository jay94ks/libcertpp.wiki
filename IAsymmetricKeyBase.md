# IAsymmetricKeyBase

`#include <certpp/crypto/keys.hpp>` --- `certpp::crypto` --- implements `IKeyBase`

Key base for asymmetric algorithms.

## Methods

### `IAsymmetricKeyBase()`

### `virtual ~IAsymmetricKeyBase() = default`

Virtual destructor.

### `virtual SKeySize keySize() const = 0`

**Returns:** The key size, in the algorithm's natural unit (typically bits).

### `inline EAsymmetrics algorithm() const`

**Returns:** Which built-in algorithm produced this key -- e.g. to pick the right SubjectPublicKeyInfo/signature OID when embedding it in a certificate, without the caller having to separately track which IAsymmetric it came from.

## Example

Reads the algorithm and size an asymmetric key carries with it, which is what lets an encoder pick the right OID without the caller tracking which IAsymmetric produced the key. keySize() is in bits here.

```cpp
// given: const crypto::IAsymmetricKeyBasePtr& key
if (key->algorithm() == crypto::EASYM_UNKNOWN) {
    return; // a key that never came out of an IAsymmetric factory
}

if (key->algorithm() == crypto::EASYM_RSA && key->keySize() < 2048) {
    return; // too short for this deployment to accept
}

COctet encoded;
if (key->serialize(encoded) != ERET_OK) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/keys.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

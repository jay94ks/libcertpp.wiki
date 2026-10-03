# ISymmetricKey

`#include <certpp/crypto/keys.hpp>` --- `certpp::crypto`

Key base for symmetric algorithms.

## Methods

### `virtual ~ISymmetricKey() = default`

Virtual destructor.

### `virtual size_t keySize() const = 0`

**Returns:** The key size, in bytes.

### `inline ESymmetrics algorithm() const`

**Returns:** The symmetric algorithm of this key.

### `inline const COctet& keyData() const`

**Returns:** The key data.

## Example

Imports raw key material -- from a KDF, say -- and reads back what the algorithm made of it. keySize() here is in *bytes*, unlike the bit counts SKeySizeSpec and generateKey() deal in.

```cpp
// given: const crypto::ISymmetricPtr& algo, const SReadOnlyByteSpan& derived
crypto::ISymmetricKeyPtr key = algo->createKey(derived);
if (!key) {
    return; // derived.size is not a legal length for this algorithm
}

if (key->keySize() != derived.size) {
    return;
}

// keyData() is the material itself -- secret, and not something to log.
SReadOnlyByteSpan raw = key->keyData().toSpan();
if (raw.size != key->keySize()) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/keys.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

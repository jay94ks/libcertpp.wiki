# ESymmetrics

`#include <certpp/crypto/keys.hpp>` --- `certpp::crypto`

Enumeration of supported symmetric cryptographic algorithms.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `ESYM_AES` | `0` | Advanced Encryption Standard |
| `ESYM_DES` |  | Data Encryption Standard |
| `ESYM_3DES` |  | Triple Data Encryption Standard |
| `ESYM_CHACHA20` |  | ChaCha20 stream cipher |
| `ESYM_MAX` |  | Maximum value for the enumeration |
| `ESYM_UNKNOWN` | `0xffffu` | Unknown algorithm |

## Example

Selects which built-in symmetric algorithm builtIn() returns, and travels on every key that algorithm produces so a caller does not have to track it separately.

```cpp
// given: crypto::ESymmetrics which
crypto::ISymmetricPtr algo = crypto::ISymmetric::builtIn(which);
if (!algo) {
    return; // ESYM_MAX, ESYM_UNKNOWN and anything not built in
}

crypto::ISymmetricKeyPtr key;
if (algo->generateKey(key, crypto::SKeySizeSpec(256)) != ERET_OK) {
    return; // 256 bits is legal for AES and ChaCha20, but not for DES (64) or 3DES (up to 192)
}

if (key->algorithm() != which) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/keys.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

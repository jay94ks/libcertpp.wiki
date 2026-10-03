# EHashers

`#include <certpp/crypto/hasher.hpp>` --- `certpp::crypto`

The hash algorithms this library implements (see crypto/hashers/ for each concrete
IHasher). Used to select which hasher IHasher::create() constructs, and to identify a
digest algorithm throughout the crypto/x509 modules (e.g. a certificate's own signature
digest, or RSASSA-PSS's hash/MGF1 parameters).

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `EHASH_UNKNOWN` | `0` |  |
| `EHASH_MD5` |  | MD5 hash algorithm |
| `EHASH_SHA1` |  | SHA-1 hash algorithm |
| `EHASH_SHA224` |  | SHA-224 hash algorithm |
| `EHASH_SHA256` |  | SHA-256 hash algorithm |
| `EHASH_SHA384` |  | SHA-384 hash algorithm |
| `EHASH_SHA512` |  | SHA-512 hash algorithm |
| `EHASH_SHA3_256` |  | SHA3-256 hash algorithm (FIPS 202) |
| `EHASH_SHA3_512` |  | SHA3-512 hash algorithm (FIPS 202) |
| `EHASH_SHAKE128` |  | SHAKE-128 hash algorithm |
| `EHASH_SHAKE256` |  | SHAKE-256 hash algorithm |
| `EHASH_MD4` |  | MD4 hash algorithm (broken; legacy interop only) |
| `EHASH_BLAKE2S` |  | BLAKE2s hash algorithm (RFC 7693), 32-byte digest |
| `EHASH_STREEBOG256` |  | GOST R 34.11-2012 ("Streebog"), 256-bit hash code (RFC 6986) |
| `EHASH_STREEBOG512` |  | GOST R 34.11-2012 ("Streebog"), 512-bit hash code (RFC 6986) |
| `EHASH_MAX` |  |  |

## Example

Selects which hasher IHasher::create() builds. Store the algorithm's OID or name if you need to persist the choice -- never the enumerator's integer value, which is a build-time detail that crosses an ABI boundary as new hashers are appended.

```cpp
// given: crypto::EHashers which, const SReadOnlyByteSpan& message
crypto::IHasherPtr hasher;
if (crypto::IHasher::create(which, hasher) != ERET_OK) {
    return; // EHASH_UNKNOWN, EHASH_MAX and anything unimplemented land here
}

TArray<uint8_t> digest;
digest.resize(hasher->byteWidth());

hasher->push(message);
if (!hasher->finish(SByteSpan(digest.begin(), digest.size()))) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/hasher.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hasher.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

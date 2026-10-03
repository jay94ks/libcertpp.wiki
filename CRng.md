# CRng

`#include <certpp/crypto/rng.hpp>` --- `certpp::crypto`

Random number generation utility, backed directly by the operating system's CSPRNG
(BCryptGenRandom on Windows; /dev/urandom on POSIX) rather than any third-party
library, falling back to std::random_device only if the OS API is unavailable and
the CERTPP_RNG_FALLBACK build option (ON by default) is enabled.

## Methods

### `static ERetCode fill(const SByteSpan& out)`

Fills out with random bytes.

- **`out`** --- The buffer to fill.

**Returns:** ERET_OK on success; ERET_NOTSUP if the OS entropy source failed and the std::random_device fallback is disabled; ERET_UNKNOWN if the fallback itself failed.

### `template<typename T> static inline ERetCode fill(T& out, size_t size)`

Fills out with random bytes.
@tparam T The type of the elements in the buffer.

- **`out`** --- The buffer to fill.
- **`size`** --- The number of elements in the buffer.

**Returns:** ERET_OK on success; ERET_NOTSUP if the OS entropy source failed and the std::random_device fallback is disabled; ERET_UNKNOWN if the fallback itself failed.

### `static ERetCode fillNonZero(const SByteSpan& out)`

Fills out with random nonzero bytes, via rejection sampling over fill(). Needed by
padding schemes that forbid zero bytes (e.g. RSAES-PKCS1-v1_5, RFC 8017 7.2.1).

- **`out`** --- The buffer to fill.

**Returns:** ERET_OK on success; the first failing fill() call's ERetCode otherwise.

## Example

Fills a nonce and a PKCS#1 v1.5 padding string from the OS CSPRNG. fillNonZero() is the variant that padding needs, where a zero byte would terminate the padding string early.

```cpp
uint8_t nonce[12];
SByteSpan nonceSpan(nonce, sizeof(nonce));
if (crypto::CRng::fill(nonceSpan) != ERET_OK) {
    return; // there is no safe degraded mode -- do not fall back to rand()
}

uint8_t padding[64];
SByteSpan paddingSpan(padding, sizeof(padding));
if (crypto::CRng::fillNonZero(paddingSpan) != ERET_OK) {
    return;
}

// ... build the encoded message, then clear the padding.
CSecure::zero(paddingSpan);
```

---

*Reference generated from [`certpp/crypto/rng.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/rng.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

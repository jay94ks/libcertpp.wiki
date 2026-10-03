# SRsaPssParams

`#include <certpp/x509/cert.hpp>` --- `certpp::x509`

The RSASSA-PSS-params (RFC 4055 3.1) carried in an id-RSASSA-PSS signature
AlgorithmIdentifier's "parameters" field, as parsed out of a certificate.

All four ASN.1 fields are DEFAULTed, and DER omits a field that equals its default, so a
value this struct reports isn't necessarily one the certificate spelled out -- a
default-constructed instance already holds exactly the four defaults an empty
RSASSA-PSS-params SEQUENCE means (SHA-1, MGF1 with SHA-1, a 20-byte salt, trailerFieldBC).

## Fields

- `crypto::EHashers hashAlgo`
- `crypto::EHashers mgfHashAlgo`
- `size_t saltLength`
- `uint32_t trailerField`

## Methods

### `SRsaPssParams()`

Constructs an SRsaPssParams holding RSASSA-PSS-params' own DER defaults.

## Example

Reads the RSASSA-PSS parameters a certificate's signature was actually made with. All four fields are DEFAULTed, so a default-constructed SRsaPssParams already means SHA-1/MGF1-SHA-1/ salt 20 -- almost never what a real certificate uses, which is why these must be read.

```cpp
// given: const CCert& cert
SRsaPssParams pss;
if (!cert.rsaPssParams(pss)) {
    return; // not an id-RSASSA-PSS signature, or its parameters did not parse
}

// A SHA-256 PSS certificate reports EHASH_SHA256 with saltLength 32, not the 20-byte default.
IHasherPtr hasher;
if (IHasher::create(pss.hashAlgo, hasher) != ERET_OK) {
    return;
}

if (pss.mgfHashAlgo != pss.hashAlgo || pss.trailerField != 1) {
    return; // legal to encode, but not a shape this library's own verifyPss() expresses
}
// verifyBy() applies all of this itself; this is the route for verifying by hand
```

---

*Reference generated from [`certpp/x509/cert.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/cert.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

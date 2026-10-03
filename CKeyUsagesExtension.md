# CKeyUsagesExtension

`#include <certpp/x509/exts/ku.hpp>` --- `certpp::x509` --- implements `IExtension`

KeyUsage (RFC 5280 4.2.1.3, OID 2.5.29.15): the purposes this certificate's public
key may be used for.

## Constants

- `static constexpr const char* OID = "2.5.29.15"` --- id-ce-keyUsage

## Methods

### `CKeyUsagesExtension(const COctet& value)`

Parses a KeyUsage extension from its raw extnValue.

- **`value`** --- The extension's raw extnValue bytes.

### `inline uint16_t bits() const`

The decoded key usages: a bitwise combination of EKeyUsages flags. EKUSE_NONE
if value didn't decode as a BIT STRING.

**Returns:** The key usages.

### `bool encode(CBuffer& out) const override`

## Example

Checks that a CA's key is actually permitted to sign certificates before a path is built through it. Reading the extension rather than CCert::keyUsages() is the point: that shortcut returns EKUSE_NONE both for an absent extension (no restriction) and for one that permits nothing, and those two mean opposite things.

```cpp
// given: const CCert& caCert
auto ku = caCert.extension<CKeyUsagesExtension>();
if (!ku) {
    return; // no KeyUsage extension at all: the key is unrestricted
}

if ((ku->bits() & EKUSE_KEY_CERT_SIGN) == 0) {
    return; // present, and this key may not verify certificate signatures -- whatever
            // BasicConstraints claims about it being a CA
}

if ((ku->bits() & EKUSE_CRL_SIGN) != 0) {
    // the same CA key may also sign the CRL this certificate's CDP points at
}
```

---

*Reference generated from [`certpp/x509/exts/ku.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/ku.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

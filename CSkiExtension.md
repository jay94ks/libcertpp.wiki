# CSkiExtension

`#include <certpp/x509/exts/ski.hpp>` --- `certpp::x509` --- implements `IExtension`

SubjectKeyIdentifier (RFC 5280 4.2.1.2, OID 2.5.29.14): an opaque identifier for
this certificate's public key, typically its SHA-1 hash, used to match against a child
certificate's AuthorityKeyIdentifier when building a certification path.

## Constants

- `static constexpr const char* OID = "2.5.29.14"` --- id-ce-subjectKeyIdentifier

## Methods

### `CSkiExtension(const COctet& value)`

Parses a SubjectKeyIdentifier extension from its raw extnValue.

- **`value`** --- The extension's raw extnValue bytes.

### `inline const COctet& keyIdentifier() const`

The key identifier bytes. Empty if value didn't decode as an OCTET STRING.

**Returns:** The key identifier.

### `bool encode(CBuffer& out) const override`

## Example

Reads the bytes a store indexes CA certificates by: a child's CAkiExtension names the issuer it wants by exactly this value. The bytes are opaque -- usually the SHA-1 of the public key, but nothing requires that -- so they are compared, never recomputed and checked.

```cpp
// given: const CCert& caCert
auto ski = caCert.extension<CSkiExtension>();
if (!ski) {
    return; // no SubjectKeyIdentifier: children of this CA can only name it by issuer DN
}

const COctet& keyId = ski->keyIdentifier();
if (keyId.empty()) {
    return; // present, but its extnValue didn't decode as an OCTET STRING
}

// keyId.toPtr()/keyId.size() is the key to store caCert under in the issuer store that
// CAkiExtension lookups go through. 20 bytes is RFC 5280 4.2.1.2's method-1 length, but a
// CA may choose any other, so nothing here may assume a length.
```

---

*Reference generated from [`certpp/x509/exts/ski.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/ski.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

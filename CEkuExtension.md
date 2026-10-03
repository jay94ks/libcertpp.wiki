# CEkuExtension

`#include <certpp/x509/exts/eku.hpp>` --- `certpp::x509` --- implements `IExtension`

ExtKeyUsageSyntax (RFC 5280 4.2.1.12, OID 2.5.29.37): the specific purposes
(KeyPurposeId OIDs) this certificate's key may additionally be restricted to, beyond
KeyUsage's coarser bit flags.

## Constants

- `static constexpr const char* OID = "2.5.29.37"` --- id-ce-extKeyUsage
- `static constexpr const char* OID_SERVER_AUTH = "1.3.6.1.5.5.7.3.1"`
- `static constexpr const char* OID_CLIENT_AUTH = "1.3.6.1.5.5.7.3.2"`
- `static constexpr const char* OID_CODE_SIGNING = "1.3.6.1.5.5.7.3.3"`
- `static constexpr const char* OID_EMAIL_PROTECTION = "1.3.6.1.5.5.7.3.4"`
- `static constexpr const char* OID_TIME_STAMPING = "1.3.6.1.5.5.7.3.8"`
- `static constexpr const char* OID_OCSP_SIGNING = "1.3.6.1.5.5.7.3.9"`
- `static constexpr const char* OID_ANY_EXTENDED_KEY_USAGE = "2.5.29.37.0"`

## Methods

### `CEkuExtension(const COctet& value)`

Parses an ExtendedKeyUsage extension from its raw extnValue.

- **`value`** --- The extension's raw extnValue bytes.

### `inline const TArray<CString>& purposes() const`

The decoded KeyPurposeId OIDs, as dotted-decimal text. Empty if value didn't
decode as a SEQUENCE OF OBJECT IDENTIFIER.

**Returns:** The purposes.

### `bool has(const char* purposeOid) const`

Checks whether a specific KeyPurposeId OID is present.

- **`purposeOid`** --- The dotted-decimal OID to look for (e.g. OID_SERVER_AUTH).

**Returns:** true if present.

### `bool encode(CBuffer& out) const override`

## Example

Decides whether a certificate may be used for TLS server authentication. The two failure modes run opposite ways: no ExtendedKeyUsage at all means the key is unrestricted and the use is permitted, while an ExtendedKeyUsage that exists and omits serverAuth forbids it outright.

```cpp
// given: const CCert& cert
auto eku = cert.extension<CEkuExtension>();
if (!eku) {
    return; // unrestricted: a certificate with no EKU may be used for anything
}

if (eku->has(CEkuExtension::OID_SERVER_AUTH)) {
    return; // explicitly permitted
}

if (eku->has(CEkuExtension::OID_ANY_EXTENDED_KEY_USAGE)) {
    return; // anyExtendedKeyUsage waives the restriction the extension otherwise imposes
}

// Present, and serverAuth is not among its purposes: refuse this certificate for TLS,
// however valid the rest of it is. A code-signing certificate lands here.
```

---

*Reference generated from [`certpp/x509/exts/eku.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/eku.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

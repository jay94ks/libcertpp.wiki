# CSanExtension

`#include <certpp/x509/exts/san.hpp>` --- `certpp::x509` --- implements `IExtension`

SubjectAltName (RFC 5280 4.2.1.6, OID 2.5.29.17): additional identities bound to
the certificate's subject (DNS names, IP addresses, email addresses, etc.), the field
most TLS/S-MIME implementations actually match a peer's identity against.

## Constants

- `static constexpr const char* OID = "2.5.29.17"` --- id-ce-subjectAltName

## Methods

### `CSanExtension(const COctet& value)`

Parses a SubjectAltName extension from its raw extnValue.

- **`value`** --- The extension's raw extnValue bytes.

### `inline const TArray<CGeneralName>& names() const`

The decoded alternative names. Empty if value didn't decode as a GeneralNames
SEQUENCE.

**Returns:** The names.

### `bool encode(CBuffer& out) const override`

## Example

Matches a peer's hostname against the certificate. SubjectAltName is the field identity is matched against -- a hostname that only appears in the subject DN's common name is not a match, and a certificate with no SAN at all fails rather than falling back to the CN.

```cpp
// given: const CCert& cert, const CString& expectedHost
auto san = cert.extension<CSanExtension>();
if (!san) {
    return; // no SubjectAltName: reject, rather than reading cert.subject()'s CN instead
}

for (const CGeneralName& name : san->names()) {
    if (name.type() != EGNAME_DNS) {
        continue; // an iPAddress entry carries 4 or 16 bytes in raw(), not text()
    }

    if (name.text().compare(expectedHost.toPtr()) == 0) {
        return; // this certificate is bound to the host being connected to
    }
}

// No SAN entry matched: reject, even if cert.subject()'s CN happens to equal expectedHost.
```

---

*Reference generated from [`certpp/x509/exts/san.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/san.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

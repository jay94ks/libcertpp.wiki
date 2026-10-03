# CAccessDescription

`#include <certpp/x509/access.hpp>` --- `certpp::x509`

One AccessDescription (RFC 5280 4.2.2.1): how to reach one service (e.g. an OCSP
responder, or the issuing CA's own certificate) related to the issuing CA.

## Methods

### `CAccessDescription() = default`

Constructs an empty AccessDescription.

### `CAccessDescription(const CString& accessMethod, const CGeneralName& accessLocation)`

Constructs an AccessDescription from its decoded fields.

- **`accessMethod`** --- The access method OID's dotted-decimal text.
- **`accessLocation`** --- The decoded access location.

### `inline const CString& accessMethod() const`

The access method OID's dotted-decimal text (e.g.
CAiaExtension::OID_OCSP_METHOD).

**Returns:** The access method OID.

### `inline const CGeneralName& accessLocation() const`

Where to reach the service (typically a uniformResourceIdentifier).

**Returns:** The access location.

### `bool encode(CBuffer& out) const`

Encodes this AccessDescription as its own SEQUENCE tag-length-value, appending
it to out.

- **`out`** --- The destination array; the encoded TLV is appended to whatever it already holds.

**Returns:** true on success; false if accessMethod() or accessLocation() can't be encoded.

## Example

Picks the OCSP responder out of a certificate's AuthorityInformationAccess extension. accessMethod() is an OID in dotted-decimal text, so match it against the id-ad-ocsp constant rather than guessing the service from the location's URL scheme.

```cpp
// given: const CCert& cert
auto aia = cert.extension<CAiaExtension>();
if (!aia) {
    return;
}

CString ocspUrl;
for (const CAccessDescription& desc : aia->descriptions()) {
    if (desc.accessMethod() == CString(CAiaExtension::OID_OCSP_METHOD)
        && desc.accessLocation().type() == EGNAME_URI)
    {
        ocspUrl = desc.accessLocation().text();
        break;
    }
}
// ocspUrl stays empty when this certificate names no OCSP responder at all
```

---

*Reference generated from [`certpp/x509/access.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/access.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

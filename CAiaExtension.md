# CAiaExtension

`#include <certpp/x509/exts/aia.hpp>` --- `certpp::x509` --- implements `IExtension`

AuthorityInformationAccess (RFC 5280 4.2.2.1, OID 1.3.6.1.5.5.7.1.1): how to reach
services related to the issuing CA -- most commonly an OCSP responder
(OID_OCSP_METHOD) and/or a URL to fetch the issuing CA's own certificate
(OID_CA_ISSUERS_METHOD).

## Constants

- `static constexpr const char* OID = "1.3.6.1.5.5.7.1.1"` --- id-pe-authorityInfoAccess
- `static constexpr const char* OID_OCSP_METHOD = "1.3.6.1.5.5.7.48.1"` --- id-ad-ocsp
- `static constexpr const char* OID_CA_ISSUERS_METHOD = "1.3.6.1.5.5.7.48.2"` --- id-ad-caIssuers

## Methods

### `CAiaExtension(const COctet& value)`

Parses an AuthorityInformationAccess extension from its raw extnValue.

- **`value`** --- The extension's raw extnValue bytes.

### `inline const TArray<CAccessDescription>& descriptions() const`

The decoded access descriptions. Empty if value didn't decode as a SEQUENCE OF
AccessDescription.

**Returns:** The access descriptions.

### `bool encode(CBuffer& out) const override`

## Example

Finds the OCSP responder to ask about this certificate. AuthorityInformationAccess holds several kinds of location at once, so the accessMethod OID has to be matched before the accessLocation means anything -- and what comes back is a URI this process still has to fetch itself; the extension only says where to look.

```cpp
// given: const CCert& cert
auto aia = cert.extension<CAiaExtension>();
if (!aia) {
    return; // no AIA: there is no OCSP responder to ask, and no issuer URL to chase
}

CString ocspUri;
CString caIssuersUri;
for (const CAccessDescription& ad : aia->descriptions()) {
    if (ad.accessLocation().type() != EGNAME_URI) {
        continue; // a directoryName accessLocation is legal but not fetchable as a URL
    }
    if (ad.accessMethod().compare(CAiaExtension::OID_OCSP_METHOD) == 0) {
        ocspUri = ad.accessLocation().text();
    } else if (ad.accessMethod().compare(CAiaExtension::OID_CA_ISSUERS_METHOD) == 0) {
        caIssuersUri = ad.accessLocation().text();
    }
}

if (!ocspUri.empty()) {
    // POST a COcspRequest to ocspUri from here; caIssuersUri serves the issuing CA's own
    // certificate, for a peer that sent an incomplete chain
}
```

---

*Reference generated from [`certpp/x509/exts/aia.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/aia.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

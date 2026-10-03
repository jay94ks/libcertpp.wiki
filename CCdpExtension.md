# CCdpExtension

`#include <certpp/x509/exts/cdp.hpp>` --- `certpp::x509` --- implements `IExtension`

CRLDistributionPoints (RFC 5280 4.2.1.13, OID 2.5.29.31): where to find the
certificate revocation list(s) covering this certificate.

## Constants

- `static constexpr const char* OID = "2.5.29.31"` --- id-ce-cRLDistributionPoints

## Methods

### `CCdpExtension(const COctet& value)`

Parses a CRLDistributionPoints extension from its raw extnValue.

- **`value`** --- The extension's raw extnValue bytes.

### `inline const TArray<CDistributionPoint>& points() const`

The decoded distribution points. Empty if value didn't decode as a SEQUENCE OF
DistributionPoint.

**Returns:** The distribution points.

### `bool encode(CBuffer& out) const override`

## Example

Collects the URL of a CRL that covers the revocation reason being checked. A distribution point with no reasons field covers every reason; one that names reasons is a partition, and skipping the partition that carries the reason you care about looks exactly like "not revoked".

```cpp
// given: const CCert& cert
auto cdp = cert.extension<CCdpExtension>();
if (!cdp) {
    return; // no CRL distribution point published; revocation has to come from OCSP
}

CString crlUri;
for (const CDistributionPoint& point : cdp->points()) {
    if (point.hasReasons() && (point.reasons() & ECRLR_KEY_COMPROMISE) == 0) {
        continue; // this partition does not cover keyCompromise
    }

    for (const CGeneralName& name : point.fullName()) {
        if (name.type() == EGNAME_URI) {
            crlUri = name.text();
        }
    }
}

if (!crlUri.empty()) {
    // fetch crlUri, parse it with CCrlReader, and verifyBy() the issuer before trusting it
}
```

---

*Reference generated from [`certpp/x509/exts/cdp.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/cdp.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# CDistributionPoint

`#include <certpp/x509/access.hpp>` --- `certpp::x509`

One DistributionPoint (RFC 5280 4.2.1.13): where to find the CRL(s) covering (all
or part of) a certificate's revocation reasons.

## Methods

### `CDistributionPoint() = default`

Constructs an empty (all fields absent) DistributionPoint.

### `CDistributionPoint( const TArray<CGeneralName>& fullName, const COctet& nameRelativeToCrlIssuer, bool hasReasons, uint16_t reasons, const TArray<CGeneralName>& crlIssuer )`

Constructs a DistributionPoint from its decoded fields.

- **`fullName`** --- The CRL issuer's own alternative names to fetch the CRL from (mutually exclusive with nameRelativeToCrlIssuer -- pass an empty array to use the latter instead).
- **`nameRelativeToCrlIssuer`** --- The raw, still-DER-encoded RelativeDistinguishedName content, used only when fullName is empty.
- **`hasReasons`** --- Whether reasons is present.
- **`reasons`** --- Which revocation reasons the CRL(s) at this distribution point cover; only meaningful when hasReasons is true.
- **`crlIssuer`** --- The CRL issuer, if different from the certificate's own issuer.

### `inline const TArray<CGeneralName>& fullName() const`

The CRL issuer's own alternative names to fetch the CRL from, given as a full
DistributionPointName (the fullName CHOICE alternative -- by far the one seen in
practice). Empty if absent, or if nameRelativeToCrlIssuer() was used instead.

**Returns:** The names.

### `inline const COctet& nameRelativeToCrlIssuer() const`

The raw, still-DER-encoded RelativeDistinguishedName content, for the
nameRelativeToCRLIssuer CHOICE alternative (relative to the certificate's own issuer)
-- not deeply parsed, since it's rarely used in practice. Empty if absent, or if
fullName() was used instead.

**Returns:** The raw RDN content.

### `inline bool hasReasons() const`

Whether reasons() is present. Its absence means the CRL(s) at this
distribution point cover every revocation reason.

**Returns:** true if present.

### `inline uint16_t reasons() const`

Which revocation reasons the CRL(s) at this distribution point cover: a
bitwise combination of ECrlReasons flags. Only meaningful when hasReasons() is true.

**Returns:** The reasons.

### `inline const TArray<CGeneralName>& crlIssuer() const`

The CRL issuer, if different from the certificate's own issuer. Empty in the
overwhelmingly common case (the certificate's own issuer also issues its CRL).

**Returns:** The names.

### `static bool decode(SReadOnlyByteSpan content, CDistributionPoint& out)`

Decodes one DistributionPoint from its own SEQUENCE's content octets.

- **`content`** --- The DistributionPoint SEQUENCE's own content octets.
- **`out`** --- Receives the decoded DistributionPoint.

**Returns:** true on success (every field is OPTIONAL, so an empty SEQUENCE succeeds too).

### `bool encode(CBuffer& out) const`

Encodes this DistributionPoint as its own SEQUENCE tag-length-value, the
inverse of decode(), appending it to out.

- **`out`** --- The destination array; the encoded TLV is appended to whatever it already holds.

**Returns:** true on success; false if fullName()/crlIssuer() contains a GeneralName that can't be encoded.

## Example

Reads the CRL locations out of a CRLDistributionPoints extension. hasReasons() being false is not "no reasons" -- it means the CRL at this point covers every revocation reason, which is the case to handle rather than skip.

```cpp
// given: const CCert& cert
auto cdp = cert.extension<CCdpExtension>();
if (!cdp) {
    return;
}

for (const CDistributionPoint& point : cdp->points()) {
    if (point.hasReasons() && (point.reasons() & ECRLR_KEY_COMPROMISE) == 0) {
        continue; // this point's CRL would not list a key-compromise revocation
    }

    if (!point.crlIssuer().empty()) {
        continue; // issued by a different CA than the certificate's own issuer
    }

    for (const CGeneralName& name : point.fullName()) {
        if (name.type() == EGNAME_URI) {
            // name.text() is a CRL to fetch and hand to CCrlReader::decode()
        }
    }
}
```

---

*Reference generated from [`certpp/x509/access.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/access.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

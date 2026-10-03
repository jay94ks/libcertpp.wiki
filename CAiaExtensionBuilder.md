# CAiaExtensionBuilder

`#include <certpp/x509/exts/aia.hpp>` --- `certpp::x509` --- implements `IExtensionBuilder`

Builds an AuthorityInformationAccess extension (see CAiaExtension).

## Methods

### `inline CAiaExtensionBuilder& addDescription(const CAccessDescription& description)`

Adds an access description.

- **`description`** --- The access description to add.

**Returns:** A reference to this builder, for chaining.

### `IExtensionPtr build() const override`

## Example

Attaches the two access descriptions a public CA normally publishes: an OCSP responder, and a URL serving this CA's own certificate so a relying party that received an incomplete chain can complete it. RFC 5280 4.2.2.1 requires AIA to be non-critical, so nothing here sets the critical flag.

```cpp
// given: CCertBuilder& builder
CAiaExtensionBuilder aia;
aia.addDescription(CAccessDescription(
    CAiaExtension::OID_OCSP_METHOD,
    CGeneralName(EGNAME_URI, CString("http://ocsp.example.com/"))
));
aia.addDescription(CAccessDescription(
    CAiaExtension::OID_CA_ISSUERS_METHOD,
    CGeneralName(EGNAME_URI, CString("http://crt.example.com/issuing-ca.cer"))
));

IExtensionPtr ext = aia.build();
if (!ext) {
    return; // a malformed method OID, or non-ASCII text in a URI, encodes to nothing
}

builder.extensions.add(ext);
```

---

*Reference generated from [`certpp/x509/exts/aia.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/aia.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# CEkuExtensionBuilder

`#include <certpp/x509/exts/eku.hpp>` --- `certpp::x509` --- implements `IExtensionBuilder`

Builds an ExtendedKeyUsage extension (see CEkuExtension).

## Methods

### `inline CEkuExtensionBuilder& addPurpose(const CString& purposeOid)`

Adds a KeyPurposeId OID (e.g. CEkuExtension::OID_SERVER_AUTH).

- **`purposeOid`** --- The dotted-decimal OID to add.

**Returns:** A reference to this builder, for chaining.

### `IExtensionPtr build() const override`

## Example

Restricts a leaf to the two TLS roles it actually fills. Every addPurpose() widens what the certificate may do, so the restriction is in what is left out -- and adding OID_ANY_EXTENDED_KEY_USAGE alongside them would cancel the whole extension's effect.

```cpp
// given: CCertBuilder& builder
CEkuExtensionBuilder eku;
eku.addPurpose(CEkuExtension::OID_SERVER_AUTH);
eku.addPurpose(CEkuExtension::OID_CLIENT_AUTH);

IExtensionPtr ext = eku.build();
if (!ext) {
    return; // a purpose string that isn't well-formed dotted-decimal encodes to nothing
}

builder.extensions.add(ext);
```

---

*Reference generated from [`certpp/x509/exts/eku.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/eku.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

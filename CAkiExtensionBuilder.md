# CAkiExtensionBuilder

`#include <certpp/x509/exts/aki.hpp>` --- `certpp::x509` --- implements `IExtensionBuilder`

Builds an AuthorityKeyIdentifier extension (see CAkiExtension).

## Methods

### `inline CAkiExtensionBuilder& setKeyIdentifier(const COctet& keyIdentifier)`

Sets the issuing CA's key identifier, matching its own
CSkiExtension::keyIdentifier().

- **`keyIdentifier`** --- The key identifier bytes.

**Returns:** A reference to this builder, for chaining.

### `inline CAkiExtensionBuilder& addAuthorityCertIssuer(const CGeneralName& name)`

Adds a name to the issuing certificate's issuer, an alternative to
keyIdentifier().

- **`name`** --- The name to add.

**Returns:** A reference to this builder, for chaining.

### `inline CAkiExtensionBuilder& setAuthorityCertSerialNumber(const COctet& serialNumber)`

Sets the issuing certificate's serial number, paired with
authorityCertIssuer() as an alternative to keyIdentifier(). Raw two's-complement
big-endian content, same convention as CCert::serialNumber().

- **`serialNumber`** --- The serial number bytes.

**Returns:** A reference to this builder, for chaining.

### `IExtensionPtr build() const override`

## Example

Points a certificate being issued at the key that signed it, by copying the issuer's own SubjectKeyIdentifier bytes verbatim. Copy them rather than recomputing a hash of the issuer's public key: the CA chose those bytes, and only a value that matches its CSkiExtension exactly lets a path builder pair the two.

```cpp
// given: CCertBuilder& builder, const CCert& issuerCert
COctet issuerSki;
if (issuerCert.subjectKeyIdentifier(issuerSki) != ERET_OK) {
    return; // the issuer carries no SubjectKeyIdentifier, so there is nothing to point at
}

CAkiExtensionBuilder aki;
aki.setKeyIdentifier(issuerSki);

// Deliberately no addAuthorityCertIssuer()/setAuthorityCertSerialNumber(): that pair pins
// this certificate to one exact issuing certificate, which stops resolving the moment the
// CA re-issues or gets cross-signed. The key identifier survives both.

IExtensionPtr ext = aki.build();
if (!ext) {
    return;
}

builder.extensions.add(ext);
```

---

*Reference generated from [`certpp/x509/exts/aki.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/aki.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

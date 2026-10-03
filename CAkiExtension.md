# CAkiExtension

`#include <certpp/x509/exts/aki.hpp>` --- `certpp::x509` --- implements `IExtension`

AuthorityKeyIdentifier (RFC 5280 4.2.1.1, OID 2.5.29.35): identifies the issuing
CA's key used to sign this certificate -- keyIdentifier() is by far the most commonly
populated field in practice, meant to match a candidate issuer's own
CSkiExtension when building a certification path.
authorityCertIssuer()/authorityCertSerialNumber() are an alternative (rarely used)
identification method and are usually both empty.

## Constants

- `static constexpr const char* OID = "2.5.29.35"` --- id-ce-authorityKeyIdentifier

## Methods

### `CAkiExtension(const COctet& value)`

Parses an AuthorityKeyIdentifier extension from its raw extnValue.

- **`value`** --- The extension's raw extnValue bytes.

### `inline bool hasKeyIdentifier() const`

Whether keyIdentifier() is present (every field of AuthorityKeyIdentifier is
OPTIONAL).

**Returns:** true if present.

### `inline const COctet& keyIdentifier() const`

The issuing CA's key identifier, matching its own
CSkiExtension::keyIdentifier(). Empty if absent.

**Returns:** The key identifier.

### `inline const TArray<CGeneralName>& authorityCertIssuer() const`

The issuing certificate's issuer, as an alternative to keyIdentifier(). Empty
if absent.

**Returns:** The names.

### `inline bool hasAuthorityCertSerialNumber() const`

Whether authorityCertSerialNumber() is present.

**Returns:** true if present.

### `inline const COctet& authorityCertSerialNumber() const`

The issuing certificate's serial number, paired with authorityCertIssuer() as
an alternative to keyIdentifier(). Raw two's-complement big-endian content, same
convention as CCert::serialNumber(). Empty if absent.

**Returns:** The serial number.

### `bool encode(CBuffer& out) const override`

## Example

Uses the AuthorityKeyIdentifier to pick the right key out of a CA that holds several -- a CA that has re-keyed keeps the same subject name, so the name alone no longer identifies which of its certificates signed this one. The identifier is only a hint for choosing a candidate: verifyBy() is what decides.

```cpp
// given: const CCert& cert, const CCert& candidateIssuer
auto aki = cert.extension<CAkiExtension>();
if (!aki || !aki->hasKeyIdentifier()) {
    // Every field of AuthorityKeyIdentifier is OPTIONAL, so an AKI that is present can
    // still carry no keyIdentifier at all -- fall back to matching by issuer name.
    return;
}

COctet issuerSki;
if (candidateIssuer.subjectKeyIdentifier(issuerSki) != ERET_OK) {
    return;
}

const COctet& wanted = aki->keyIdentifier();
if (wanted.size() != issuerSki.size()
    || std::memcmp(wanted.toPtr(), issuerSki.toPtr(), wanted.size()) != 0) {
    return; // a different key of the same CA, or a different CA altogether
}

if (cert.verifyBy(candidateIssuer) == ERET_OK) {
    // this one link holds -- dates, basicConstraints and revocation are still unchecked
}
```

---

*Reference generated from [`certpp/x509/exts/aki.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/aki.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

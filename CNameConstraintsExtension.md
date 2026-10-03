# CNameConstraintsExtension

`#include <certpp/x509/exts/nc.hpp>` --- `certpp::x509` --- implements `IExtension`

NameConstraints (RFC 5280 4.2.1.10, OID 2.5.29.30): restricts the namespace a CA
(this extension only has meaning on a CA certificate) is permitted or excluded from
certifying subordinate certificates for.

## Constants

- `static constexpr const char* OID = "2.5.29.30"` --- id-ce-nameConstraints

## Methods

### `CNameConstraintsExtension(const COctet& value)`

Parses a NameConstraints extension from its raw extnValue.

- **`value`** --- The extension's raw extnValue bytes.

### `inline const TArray<CGeneralSubtree>& permittedSubtrees() const`

The namespace subordinate certificates are permitted to be issued within.
Empty if absent.

**Returns:** The permitted subtrees.

### `inline const TArray<CGeneralSubtree>& excludedSubtrees() const`

The namespace subordinate certificates are excluded from being issued within
(takes precedence over permittedSubtrees() on overlap). Empty if absent.

**Returns:** The excluded subtrees.

### `bool encode(CBuffer& out) const override`

## Example

Applies a CA's name constraints to a name it is about to be trusted for. Excluded subtrees are checked first and win over any permitted subtree that also matches; and a subtree carrying a non-zero minimum or any maximum must not be honoured at all, because RFC 5280 4.2.1.10 forbids both fields outright.

```cpp
// given: const CCert& caCert, const CString& dnsName
auto nc = caCert.extension<CNameConstraintsExtension>();
if (!nc) {
    return; // an unconstrained CA: it may certify any name at all
}

for (const CGeneralSubtree& subtree : nc->excludedSubtrees()) {
    if (subtree.base().type() == EGNAME_DNS
        && subtree.base().text().compare(dnsName.toPtr()) == 0) {
        return; // excluded, regardless of what permittedSubtrees() says about it
    }
}

for (const CGeneralSubtree& subtree : nc->permittedSubtrees()) {
    if (subtree.minimum() != 0 || subtree.hasMaximum()) {
        return; // a subtree using the forbidden fields: reject the certificate
    }

    if (subtree.base().type() == EGNAME_DNS
        && subtree.base().text().compare(dnsName.toPtr()) == 0) {
        // permitted (a full matcher also walks DNS suffixes, not just exact bases)
        return;
    }
}

// A non-empty permittedSubtrees() that matched nothing excludes the name.
```

---

*Reference generated from [`certpp/x509/exts/nc.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/nc.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

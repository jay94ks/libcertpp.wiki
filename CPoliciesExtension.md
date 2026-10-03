# CPoliciesExtension

`#include <certpp/x509/exts/cp.hpp>` --- `certpp::x509` --- implements `IExtension`

CertificatePolicies (RFC 5280 4.2.1.4, OID 2.5.29.32): the policies this
certificate was issued under (e.g. domain-validated vs. extended-validation).

## Constants

- `static constexpr const char* OID = "2.5.29.32"` --- id-ce-certificatePolicies
- `static constexpr const char* OID_ANY_POLICY = "2.5.29.32.0"` --- anyPolicy

## Methods

### `CPoliciesExtension(const COctet& value)`

Parses a CertificatePolicies extension from its raw extnValue.

- **`value`** --- The extension's raw extnValue bytes.

### `inline const TArray<CPolicyInformation>& policies() const`

The decoded policies. Empty if value didn't decode as a SEQUENCE OF
PolicyInformation.

**Returns:** The policies.

### `bool encode(CBuffer& out) const override`

## Example

Checks a certificate against a policy OID a relying party insists on. anyPolicy satisfies any requirement, which is the subtlety here: a CA that asserts it has asserted nothing specific, so treating anyPolicy as a match is a policy decision and not a free one.

```cpp
// given: const CCert& cert, const char* requiredPolicyOid
auto cp = cert.extension<CPoliciesExtension>();
if (!cp) {
    return; // no CertificatePolicies: the certificate asserts no policy to match against
}

for (const CPolicyInformation& policy : cp->policies()) {
    if (policy.policyIdentifier().compare(requiredPolicyOid) == 0) {
        // the exact policy was asserted; policyQualifiersRaw() holds the CPS pointer and
        // user notices, still DER-encoded, if this caller ever needs them
        return;
    }

    if (policy.policyIdentifier().compare(CPoliciesExtension::OID_ANY_POLICY) == 0) {
        return; // accepted only because this caller chose to honour anyPolicy
    }
}

// no policy matched: reject
```

---

*Reference generated from [`certpp/x509/exts/cp.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/cp.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

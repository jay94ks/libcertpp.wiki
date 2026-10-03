# CPolicyInformation

`#include <certpp/x509/policy.hpp>` --- `certpp::x509`

One PolicyInformation (RFC 5280 4.2.1.4): a certificate policy this certificate
was issued under. policyQualifiersRaw() is kept raw (rather than modeling
PolicyQualifierInfo's CPSuri/UserNotice CHOICE in full) since callers overwhelmingly only
need policyIdentifier() itself (e.g. to check for a specific CA/Browser Forum policy OID).

## Methods

### `CPolicyInformation() = default`

Constructs an empty PolicyInformation.

### `CPolicyInformation(const CString& policyIdentifier, const COctet& qualifiersRaw)`

Constructs a PolicyInformation from its decoded fields.

- **`policyIdentifier`** --- The policy OID's dotted-decimal text.
- **`qualifiersRaw`** --- The policyQualifiers SEQUENCE's raw content, if present.

### `inline const CString& policyIdentifier() const`

The policy OID's dotted-decimal text (e.g.
CPoliciesExtension::OID_ANY_POLICY).

**Returns:** The policy identifier.

### `inline bool hasPolicyQualifiers() const`

Whether policyQualifiersRaw() is present.

**Returns:** true if present.

### `inline const COctet& policyQualifiersRaw() const`

The policyQualifiers SEQUENCE's raw, still-DER-encoded content (a SEQUENCE OF
PolicyQualifierInfo). Empty if absent.

**Returns:** The raw policy qualifiers.

### `bool encode(CBuffer& out) const`

Encodes this PolicyInformation as its own SEQUENCE tag-length-value, appending
it to out.

- **`out`** --- The destination array; the encoded TLV is appended to whatever it already holds.

**Returns:** true on success; false if policyIdentifier() isn't a well-formed dotted-decimal OID.

## Example

One certificate policy OID out of (or into) a CertificatePolicies extension. The qualifiers stay as raw DER rather than parsed, because what a caller checks is the identifier itself -- a specific CA/Browser Forum policy, or anyPolicy.

```cpp
// given: const CCert& cert, CCertBuilder& issuing
auto policies = cert.extension<CPoliciesExtension>();
if (policies) {
    for (const CPolicyInformation& policy : policies->policies()) {
        if (policy.policyIdentifier() == CString(CPoliciesExtension::OID_ANY_POLICY)) {
            // anyPolicy: this certificate asserts no named policy at all
        }
    }
}

// Asserting one on a certificate being issued; the qualifiers may simply be left empty.
CPoliciesExtensionBuilder builder;
builder.addPolicy(CPolicyInformation(CString("2.23.140.1.2.1"), COctet()));

IExtensionPtr ext = builder.build();
if (!ext) {
    return; // a policyIdentifier that is not well-formed dotted-decimal
}
issuing.extensions.add(ext);
```

---

*Reference generated from [`certpp/x509/policy.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/policy.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

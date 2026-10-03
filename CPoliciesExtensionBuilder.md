# CPoliciesExtensionBuilder

`#include <certpp/x509/exts/cp.hpp>` --- `certpp::x509` --- implements `IExtensionBuilder`

Builds a CertificatePolicies extension (see CPoliciesExtension).

## Methods

### `inline CPoliciesExtensionBuilder& addPolicy(const CPolicyInformation& policy)`

Adds a policy.

- **`policy`** --- The policy to add.

**Returns:** A reference to this builder, for chaining.

### `IExtensionPtr build() const override`

## Example

Asserts one CA-specific policy OID on a certificate being issued. The empty COctet is the policyQualifiers field: PolicyInformation keeps qualifiers as raw DER rather than modelling CPSuri/UserNotice, so passing nothing is how a certificate asserts a bare policy identifier -- which is what the overwhelming majority do.

```cpp
// given: CCertBuilder& builder
CPoliciesExtensionBuilder cp;
cp.addPolicy(CPolicyInformation(CString("1.3.6.1.4.1.99999.1.2"), COctet()));

IExtensionPtr ext = cp.build();
if (!ext) {
    return; // the policy identifier wasn't well-formed dotted-decimal
}

builder.extensions.add(ext);
```

---

*Reference generated from [`certpp/x509/exts/cp.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/cp.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

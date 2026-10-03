# IExtension

`#include <certpp/x509/ext.hpp>` --- `certpp::x509`

Interface for X.509 extensions.

## Methods

### `static IExtensionPtr create(const CString& oid, const COctet& value)`

Factory method to create an instance of IExtension. Dispatches by oid to the matching
concrete IExtension subclass under x509/exts/ (see IExtension::create()'s definition in
ext.cpp for the dispatch table); falls back to a generic, oid()/value()-only instance
for any OID this library doesn't model further, so this never returns null for a
present extension.

- **`oid`** --- The OID of the extension.
- **`value`** --- The value of the extension.

**Returns:** A shared pointer to the created IExtension instance.

### `IExtension(const CString& oid, const COctet& value)`

Constructor.

- **`oid`** --- The OID of the extension.
- **`value`** --- The value of the extension.

### `IExtension(const CString& oid, COctet&& value)`

Constructor with rvalue reference for the value.

- **`oid`** --- The OID of the extension.
- **`value`** --- The value of the extension.

### `virtual ~IExtension() = default`

Destructor.

### `inline const CString& oid() const`

Gets the OID of the extension.

**Returns:** The OID of the extension.

### `inline const COctet& value() const`

Gets the value of the extension.

**Returns:** The value of the extension.

### `inline bool critical() const`

Whether this extension was marked critical (Extension.critical, RFC 5280 4.2: "If a
CA does not recognize [a critical] extension type, then it MUST treat the certificate
as invalid" -- a relying party is expected to apply the same rule for any critical
extension type it doesn't itself recognize). Defaults to false (DER's own default for
an absent/unparsed critical field); CCert::parseExtensions() sets it to the value
actually read from a parsed certificate's Extension.critical field.

**Returns:** true if this extension was marked critical.

### `inline void critical(bool value)`

Sets whether this extension is critical. Exposed so CCert::parseExtensions() can
record the value it parsed from Extension.critical after IExtension::create()
constructs the concrete instance (every concrete subclass's own constructor only
takes oid/value, so this is set as a separate step rather than threaded through all of
them) -- and so IExtensionBuilder subclasses can opt an extension they build into
being critical.

- **`value`** --- The new critical flag.

### `virtual bool encode(CBuffer& out) const = 0`

Encodes this extension into its DER representation.

- **`out`** --- The destination buffer to append the encoded data to.

**Returns:** true on success; false if encoding fails.

## Example

create() is the factory: it dispatches on the OID to a concrete type under x509/exts/ and falls back to a generic oid()/value()-only instance for anything this library does not model, so it never returns null -- and a critical extension nobody recognizes invalidates a certificate rather than being ignorable (RFC 5280 4.2).

```cpp
// given: const CString& oid, const COctet& extnValue, bool wasCritical
IExtensionPtr ext = IExtension::create(oid, extnValue);
ext->critical(wasCritical);

auto bc = std::dynamic_pointer_cast<CBasicConstraintsExtension>(ext);
if (bc) {
    if (bc->isCa() && bc->hasPathLenConstraint()) {
        // bc->pathLenConstraint() bounds how many intermediates may follow
    }
    return;
}

if (ext->critical()) {
    return; // unrecognized and critical: refuse the certificate
}

CBuffer der;
if (!ext->encode(der)) {
    return;
}
// der holds value()'s bytes, ready to splice back into an Extension SEQUENCE
```

---

*Reference generated from [`certpp/x509/ext.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/ext.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

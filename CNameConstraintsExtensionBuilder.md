# CNameConstraintsExtensionBuilder

`#include <certpp/x509/exts/nc.hpp>` --- `certpp::x509` --- implements `IExtensionBuilder`

Builds a NameConstraints extension (see CNameConstraintsExtension).

## Methods

### `inline CNameConstraintsExtensionBuilder& addPermittedSubtree(const CGeneralSubtree& subtree)`

Adds a permitted subtree.

- **`subtree`** --- The subtree to add.

**Returns:** A reference to this builder, for chaining.

### `inline CNameConstraintsExtensionBuilder& addExcludedSubtree(const CGeneralSubtree& subtree)`

Adds an excluded subtree.

- **`subtree`** --- The subtree to add.

**Returns:** A reference to this builder, for chaining.

### `IExtensionPtr build() const override`

## Example

Constrains an intermediate to one DNS namespace, minus a sub-domain carved out of it: on overlap, the excluded subtree wins. The 0/false/0 tail of each CGeneralSubtree is minimum, hasMaximum and maximum -- RFC 5280 permits no other values, so those are the only ones to pass. NameConstraints only has meaning on a CA certificate, and must be critical.

```cpp
// given: CCertBuilder& builder
CNameConstraintsExtensionBuilder nc;
nc.addPermittedSubtree(CGeneralSubtree(
    CGeneralName(EGNAME_DNS, CString("example.com")), 0, false, 0
));
nc.addExcludedSubtree(CGeneralSubtree(
    CGeneralName(EGNAME_DNS, CString("internal.example.com")), 0, false, 0
));

IExtensionPtr ext = nc.build();
if (!ext) {
    return;
}

ext->critical(true);
builder.extensions.add(ext);
```

---

*Reference generated from [`certpp/x509/exts/nc.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/nc.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# CBasicConstraintsExtensionBuilder

`#include <certpp/x509/exts/bc.hpp>` --- `certpp::x509` --- implements `IExtensionBuilder`

Builds a BasicConstraints extension (see CBasicConstraintsExtension).

## Methods

### `inline CBasicConstraintsExtensionBuilder& setIsCa(bool isCa)`

Sets whether this certificate may act as a CA.

- **`isCa`** --- true if this certificate may act as a CA.

**Returns:** A reference to this builder, for chaining.

### `inline CBasicConstraintsExtensionBuilder& setPathLenConstraint(int64_t pathLenConstraint)`

Sets the path length constraint. Only meaningful when isCa() is true.

- **`pathLenConstraint`** --- The maximum number of non-self-issued intermediate CA certificates that may follow this one in a valid certification path.

**Returns:** A reference to this builder, for chaining.

### `inline CBasicConstraintsExtensionBuilder& clearPathLenConstraint()`

Removes a previously-set path length constraint.

**Returns:** A reference to this builder, for chaining.

### `IExtensionPtr build() const override`

## Example

Issues an intermediate that may sign end-entity certificates and nothing else: setPathLenConstraint(0) means zero further CAs may follow it, which is a real restriction, not the default. The flag has to be set explicitly -- RFC 5280 4.2.1.9 requires BasicConstraints to be critical on a CA certificate.

```cpp
// given: CCertBuilder& builder
CBasicConstraintsExtensionBuilder bc;
bc.setIsCa(true).setPathLenConstraint(0);

IExtensionPtr ext = bc.build();
if (!ext) {
    return;
}

ext->critical(true);
builder.extensions.add(ext);
```

---

*Reference generated from [`certpp/x509/exts/bc.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/bc.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

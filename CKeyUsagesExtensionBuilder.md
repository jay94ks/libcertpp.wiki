# CKeyUsagesExtensionBuilder

`#include <certpp/x509/exts/ku.hpp>` --- `certpp::x509` --- implements `IExtensionBuilder`

Builds a KeyUsage extension (see CKeyUsagesExtension).

## Methods

### `inline CKeyUsagesExtensionBuilder& setBits(uint16_t bits)`

Sets the key usages.

- **`bits`** --- A bitwise combination of EKeyUsages flags.

**Returns:** A reference to this builder, for chaining.

### `IExtensionPtr build() const override`

## Example

Gives a CA certificate the only two usages a CA key should hold. setBits() replaces the whole set rather than OR-ing into it, so the combination goes in one call -- two calls would leave only the second. RFC 5280 4.2.1.3 says KeyUsage SHOULD be critical, which is a separate step on the built extension.

```cpp
// given: CCertBuilder& builder
CKeyUsagesExtensionBuilder ku;
ku.setBits(EKUSE_KEY_CERT_SIGN | EKUSE_CRL_SIGN);

IExtensionPtr ext = ku.build();
if (!ext) {
    return;
}

ext->critical(true);
builder.extensions.add(ext);
```

---

*Reference generated from [`certpp/x509/exts/ku.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/ku.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

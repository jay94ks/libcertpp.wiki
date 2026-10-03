# IExtensionBuilder

`#include <certpp/x509/ext.hpp>` --- `certpp::x509`

Interface for building X.509 extensions.

## Methods

### `virtual ~IExtensionBuilder() = default`

Destructor.

### `virtual IExtensionPtr build() const = 0`

Builds and returns an IExtension instance.

**Returns:** A shared pointer to the created IExtension instance; nullptr if this builder's current field values can't be DER-encoded (e.g. a malformed OID string).

## Example

The interface every x509/exts/ builder implements, which is what lets one policy table hand back extensions of different types. build() reports a field it cannot DER-encode by returning null rather than throwing, and a null entry in CCertBuilder::extensions fails the whole build.

```cpp
// given: CCertBuilder& issuing
auto ku = std::make_shared<CKeyUsagesExtensionBuilder>();
ku->setBits(EKUSE_DIGITAL_SIGNATURE | EKUSE_KEY_ENCIPHERMENT);

auto eku = std::make_shared<CEkuExtensionBuilder>();
eku->addPurpose(CEkuExtension::OID_SERVER_AUTH);

IExtensionBuilderPtr policy[] = { ku, eku };

for (const IExtensionBuilderPtr& builder : policy) {
    IExtensionPtr ext = builder->build();
    if (!ext) {
        return;
    }

    ext->critical(true);
    issuing.extensions.add(ext);
}
```

---

*Reference generated from [`certpp/x509/ext.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/ext.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

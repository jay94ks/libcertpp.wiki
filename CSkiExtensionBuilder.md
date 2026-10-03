# CSkiExtensionBuilder

`#include <certpp/x509/exts/ski.hpp>` --- `certpp::x509` --- implements `IExtensionBuilder`

Builds a SubjectKeyIdentifier extension (see CSkiExtension).

## Methods

### `inline CSkiExtensionBuilder& setKeyIdentifier(const COctet& keyIdentifier)`

Sets the key identifier bytes (typically the public key's SHA-1 hash).

- **`keyIdentifier`** --- The key identifier bytes.

**Returns:** A reference to this builder, for chaining.

### `IExtensionPtr build() const override`

## Example

Computes a SubjectKeyIdentifier the RFC 5280 4.2.1.2 "method 1" way -- the SHA-1 of the subject public key -- and attaches it while issuing. The digest is taken over the serialized public key, and SubjectKeyIdentifier is never critical: it identifies a key, it does not constrain its use.

```cpp
// given: CCertBuilder& builder, const IPublicKeyPtr& subjectKey
COctet publicKeyBytes;
if (subjectKey->serialize(publicKeyBytes) != ERET_OK) {
    return;
}

IHasherPtr sha1;
if (IHasher::create(EHASH_SHA1, sha1) != ERET_OK) {
    return;
}

uint8_t digest[20];
sha1->push(publicKeyBytes.toSpan());
if (!sha1->finish(SByteSpan(digest, sizeof(digest)))) {
    return;
}

CSkiExtensionBuilder ski;
ski.setKeyIdentifier(COctet(digest, sizeof(digest)));

IExtensionPtr ext = ski.build();
if (!ext) {
    return;
}

builder.extensions.add(ext);
```

---

*Reference generated from [`certpp/x509/exts/ski.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/exts/ski.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# MD5

`#include <certpp/crypto/hashers/md5.hpp>` --- `certpp::crypto` --- implements `IHasher`

MD5 cryptographic hash function (RFC 1321). Cryptographically broken -- only useful for
interoperating with legacy certificates/fingerprints that still reference it, never for
new signatures.

## Methods

### `MD5()`

Constructs an MD5 hasher, ready to accept input.

### `void reset() override`

Resets the MD5 context to its initial state.

### `size_t push(const SReadOnlyByteSpan& buf) override`

Pushes data into the MD5 context for hashing.

- **`buf`** --- The input data to be hashed.

**Returns:** The number of bytes processed.

### `bool finish(const SByteSpan& out) override`

Finalizes the MD5 hash computation and writes the result to the output buffer.

- **`out`** --- The output buffer to store the hash result (at least byteWidth() bytes).

**Returns:** True if the hash was successfully finalized, false otherwise.

## Nested types

- `struct MD5::Context` --- Internal state for MD5 computation.

## Example

Checks a legacy fingerprint whose algorithm the data named, so the hasher comes from IHasher::create() rather than from writing `MD5` into the caller's own code.

```cpp
// given: EHashers namedByTheData, const SReadOnlyByteSpan& content, const SReadOnlyByteSpan& recordedDigest
IHasherPtr hasher;
if (IHasher::create(namedByTheData, hasher) != ERET_OK) {
    return;
}

hasher->push(content);

uint8_t digest[64];
if (hasher->byteWidth() > sizeof(digest)) {
    return;
}

SByteSpan out(digest, hasher->byteWidth());
if (!hasher->finish(out)) {
    return;
}

if (CSecure::equals(out, recordedDigest)) {
    // The fingerprint matches, which is all it says. An MD5 match is evidence that two
    // files are the same file, never that either one is authentic: colliding pairs are
    // constructible to order, so EHASH_MD5 belongs on the reading side only.
}
```

---

*Reference generated from [`certpp/crypto/hashers/md5.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hashers/md5.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

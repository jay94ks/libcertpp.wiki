# SHA1

`#include <certpp/crypto/hashers/sha1.hpp>` --- `certpp::crypto` --- implements `IHasher`

SHA-1 cryptographic hash function (FIPS 180-4). Cryptographically broken -- only useful
for interoperating with legacy certificates/fingerprints that still reference it, never
for new signatures.

## Methods

### `SHA1()`

Constructs a SHA-1 hasher, ready to accept input.

### `void reset() override`

Resets the SHA-1 context to its initial state.

### `size_t push(const SReadOnlyByteSpan& buf) override`

Pushes data into the SHA-1 context for hashing.

- **`buf`** --- The input data to be hashed.

**Returns:** The number of bytes processed.

### `bool finish(const SByteSpan& out) override`

Finalizes the SHA-1 hash computation and writes the result to the output buffer.

- **`out`** --- The output buffer to store the hash result (at least byteWidth() bytes).

**Returns:** True if the hash was successfully finalized, false otherwise.

## Nested types

- `struct SHA1::Context` --- Internal state for SHA-1 computation.

## Example

Computes RFC 5280 4.2.1.2 method (1)'s keyIdentifier -- the SHA-1 of the subjectPublicKey BIT STRING's contents. Identifiers like this are the one place SHA-1 is still correct; a new signature is not.

```cpp
// given: const SReadOnlyByteSpan& subjectPublicKeyBits, SByteSpan keyId
if (keyId.size < 20) {
    return;
}

SHA1 hasher;
hasher.push(subjectPublicKeyBits);
if (!hasher.finish(keyId)) {
    return;
}

// keyId's first 20 bytes are the identifier that goes into subjectKeyIdentifier, and that
// an authorityKeyIdentifier in an issued certificate has to repeat. Collision resistance
// is not what is being relied on here -- matching a parent to a child is.
```

---

*Reference generated from [`certpp/crypto/hashers/sha1.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hashers/sha1.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

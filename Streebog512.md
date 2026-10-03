# Streebog512

`#include <certpp/crypto/hashers/streebog512.hpp>` --- `certpp::crypto` --- implements `IHasher`

GOST R 34.11-2012 ("Streebog") with a 512-bit hash code (RFC 6986), the hash GOST R
34.10-2012 pairs with its 512-bit parameter sets.

The digest is emitted with RFC 6986's byte position 0 first -- the order every
published Streebog digest uses, which is the reverse of the order the RFC prints the
same vector in. See src/crypto/hashers/streebogcore.hpp for why.

## Methods

### `Streebog512()`

Constructs a Streebog-512 hasher, ready to accept input.

### `void reset() override`

Resets the context to its initial state (IV = 0^512).

### `size_t push(const SReadOnlyByteSpan& buf) override`

Pushes data into the context for hashing.

- **`buf`** --- The input data to be hashed.

**Returns:** The number of bytes processed.

### `bool finish(const SByteSpan& out) override`

Finalizes the hash computation and writes the result to the output buffer.

- **`out`** --- The output buffer to store the hash result (at least byteWidth() bytes).

**Returns:** True if the hash was successfully finalized, false otherwise.

## Nested types

- `struct Streebog512::Context` --- Internal state for a Streebog computation.

## Example

Compares a Streebog-512 digest against a test vector copied out of RFC 6986, which prints its vectors in the reverse of the byte order every implementation emits.

```cpp
// given: const SReadOnlyByteSpan& message, const SReadOnlyByteSpan& digestAsPrintedInRfc
if (digestAsPrintedInRfc.size != 64) {
    return;
}

Streebog512 hasher;
hasher.push(message);

uint8_t digest[64];
SByteSpan out(digest, sizeof(digest));
if (!hasher.finish(out)) {
    return;
}

// finish() writes RFC 6986's byte position 0 first, which is what every published
// Streebog digest and every GOST signature expects -- and the reverse of the order the
// RFC's own text prints. One side has to be turned around before comparing.
uint8_t expected[64];
for (size_t i = 0; i < sizeof(expected); ++i) {
    expected[i] = digestAsPrintedInRfc[sizeof(expected) - 1 - i];
}

if (CSecure::equals(out, SReadOnlyByteSpan(expected, sizeof(expected)))) {
    // matches the published vector
}
```

---

*Reference generated from [`certpp/crypto/hashers/streebog512.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hashers/streebog512.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

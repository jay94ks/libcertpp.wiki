# Streebog256

`#include <certpp/crypto/hashers/streebog256.hpp>` --- `certpp::crypto` --- implements `IHasher`

GOST R 34.11-2012 ("Streebog") with a 256-bit hash code (RFC 6986), the hash GOST R
34.10-2012 pairs with its 256-bit parameter sets.

This is *not* a truncation of Streebog-512 applied after the fact: RFC 6986 section 6.1
gives the 256-bit function its own initializing value, (00000001)^64 rather than 0^512,
so the two produce unrelated states from the very first block. The final MSB_256 cut is
only the last step of a differently-seeded computation.

The digest is emitted with RFC 6986's byte position 0 first -- the order every published
Streebog digest uses, which is the reverse of the order the RFC prints the same vector
in, and which puts MSB_256 in the *upper* half of the final state. See
src/crypto/hashers/streebogcore.hpp for why.

## Methods

### `Streebog256()`

Constructs a Streebog-256 hasher, ready to accept input.

### `void reset() override`

Resets the context to its initial state (IV = (00000001)^64).

### `size_t push(const SReadOnlyByteSpan& buf) override`

Pushes data into the context for hashing.

- **`buf`** --- The input data to be hashed.

**Returns:** The number of bytes processed.

### `bool finish(const SByteSpan& out) override`

Finalizes the hash computation and writes the result to the output buffer.

- **`out`** --- The output buffer to store the hash result (at least byteWidth() bytes).

**Returns:** True if the hash was successfully finalized, false otherwise.

## Nested types

- `struct Streebog256::Context` --- Internal state for a Streebog computation.

## Example

Hashes a message for a 256-bit GOST R 34.10-2012 signature. The 256-bit Streebog is its own function, not the 512-bit one cut short.

```cpp
// given: const SReadOnlyByteSpan& message, SByteSpan digestToSign
if (digestToSign.size < 32) {
    return;
}

Streebog256 hasher;
if (hasher.push(message) != message.size) {
    return;
}

if (!hasher.finish(digestToSign)) {
    return;
}

// RFC 6986 6.1 gives this function the initializing value (00000001)^64 where the 512-bit
// one starts from 0^512, so the two states diverge at the first block. Feeding a GOST
// 256-bit key the leading 32 bytes of a Streebog-512 digest instead produces a signature
// that verifies against nothing.
```

---

*Reference generated from [`certpp/crypto/hashers/streebog256.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hashers/streebog256.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# IHasher

`#include <certpp/crypto/hasher.hpp>` --- `certpp::crypto`

Interface for cryptographic hash functions.

## Methods

### `IHasher(size_t byteWidth)`

Constructor for the hasher interface.

- **`byteWidth`** --- The byte width of the hash output.

### `virtual ~IHasher() = default`

Destructor for the hasher interface.

### `static ERetCode create(EHashers hasherType, IHasherPtr& out)`

Creates a hasher instance based on the specified built-in hasher type.

- **`hasherType`** --- The type of the built-in hasher to create.
- **`out`** --- The shared pointer to store the created hasher instance.

**Returns:** An error code indicating the success or failure of the creation.

### `inline size_t byteWidth() const`

Returns the byte width of the hash output.

**Returns:** The byte width of the hash output.

### `virtual void reset() = 0`

Resets the hasher to its initial state.

### `virtual size_t push(const SReadOnlyByteSpan& buf) = 0`

Pushes data into the hasher.

- **`buf`** --- The data to be hashed.

**Returns:** The number of bytes successfully pushed.

### `virtual bool finish(const SByteSpan& out) = 0`

Finalizes the hash computation and writes the result to the output buffer.

- **`out`** --- The buffer to store the final hash.

**Returns:** True if the hash was successfully finalized, false otherwise.

## Example

Streams a message through a built-in hasher, obtained from the create() factory rather than constructed. byteWidth() is the digest length to allocate, and push() may be called as often as the data arrives before a single finish().

```cpp
// given: const SReadOnlyByteSpan& header, const SReadOnlyByteSpan& body
crypto::IHasherPtr hasher;
if (crypto::IHasher::create(crypto::EHASH_SHA256, hasher) != ERET_OK) {
    return;
}

if (hasher->push(header) != header.size || hasher->push(body) != body.size) {
    return;
}

uint8_t digest[64];
SByteSpan out(digest, hasher->byteWidth());
if (!hasher->finish(out)) {
    return;
}

// reset() starts a fresh message on the same instance; no reallocation.
hasher->reset();
```

---

*Reference generated from [`certpp/crypto/hasher.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hasher.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# BLAKE2s

`#include <certpp/crypto/hashers/blake2s.hpp>` --- `certpp::crypto` --- implements `IHasher`

BLAKE2s (RFC 7693), the 32-bit-word member of the BLAKE2 family, as an unkeyed hash --
from scratch, like every other hasher here.

Structurally it is a ChaCha-style permutation in a HAIFA construction, not a Merkle-Damgard
one: there is no length-padding block, the byte counter and a finalization flag are fed
directly into the last compression, and the whole thing is little-endian where the SHA-2
family is big-endian. The digest length is bound into the parameter block, so BLAKE2s-16 is
a different function from the leading 16 bytes of BLAKE2s-32 -- truncating a 32-byte digest
yourself is not the same thing as asking for a shorter one.

Added because WireGuard's handshake is built on it (its `HASH()`, its `MAC()` and its HKDF),
but it is an ordinary member of the EHashers family (EHASH_BLAKE2S) and usable anywhere a
hasher is, including under `CHmac` (whose block size for it is 64 bytes).

This class is the **unkeyed** hash only. BLAKE2's native keyed mode absorbs the key as a
padded first block rather than wrapping the hash the way HMAC does, and `IHasher` has
nowhere to put a key -- see `CBlake2sMac` (crypto/blake2smac.hpp) for that, and `CHmac`
with EHASH_BLAKE2S for the generic RFC 2104 construction over this hash. The three are
genuinely three different functions over the same key and message; they are not
interchangeable.

`finish()` is a query, as in the SHA-2 family: it pads and compresses a copy, so it may be
called repeatedly and `push()` still works afterwards.

## Constants

- `static constexpr size_t BLOCK_BYTES = 64` --- The compression function's block size, and HMAC's block size for this hash.
- `static constexpr size_t MAX_DIGEST_BYTES = 32` --- The longest digest RFC 7693 defines for BLAKE2s, and the default.

## Methods

### `explicit BLAKE2s(size_t outputBytes = MAX_DIGEST_BYTES)`

Constructs a BLAKE2s hasher, ready to accept input.

- **`outputBytes`** --- The digest length, 1..MAX_DIGEST_BYTES; anything outside that range is taken as MAX_DIGEST_BYTES, since RFC 7693 binds the length into the parameter block and has no encoding for a longer one.

### `void reset() override`

Resets the BLAKE2s context to its initial state, for the same digest length.

### `size_t push(const SReadOnlyByteSpan& buf) override`

Pushes data into the BLAKE2s context for hashing.

- **`buf`** --- The input data to be hashed.

**Returns:** The number of bytes processed.

### `bool finish(const SByteSpan& out) override`

Finalizes the BLAKE2s hash computation and writes the result to the output buffer.
Works on a copy of the state, so it may be called more than once and hashing may
continue afterwards.

- **`out`** --- The output buffer to store the hash result (at least byteWidth() bytes).

**Returns:** True if the hash was successfully finalized, false otherwise.

## Nested types

- `struct BLAKE2s::Context` --- Internal state for BLAKE2s computation.

## Example

Asks for a 16-byte BLAKE2s digest. The length is bound into BLAKE2s's parameter block, so a short digest is its own function and not a prefix of the 32-byte one.

```cpp
// given: const SReadOnlyByteSpan& message
// 1..32 is the permitted range; anything outside it is silently folded onto 32, because
// RFC 7693 has no encoding for a longer digest. Read byteWidth() back if it matters.
BLAKE2s hasher(16);

hasher.push(message);

uint8_t digest[BLAKE2s::MAX_DIGEST_BYTES];
SByteSpan out(digest, hasher.byteWidth());
if (!hasher.finish(out)) {
    return;
}

// out holds BLAKE2s-128 of message -- not the leading half of BLAKE2s-256 of the same
// bytes, which is a different value. A keyed tag is a third function again: that is
// CBlake2sMac (native keyed mode) or CHmac over EHASH_BLAKE2S, never this class with the
// key pushed in front of the message.
```

---

*Reference generated from [`certpp/crypto/hashers/blake2s.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hashers/blake2s.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

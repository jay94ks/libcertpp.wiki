# MD4

`#include <certpp/crypto/hashers/md4.hpp>` --- `certpp::crypto` --- implements `IHasher`

MD4 cryptographic hash function (RFC 1320). Cryptographically broken -- only useful for
interoperating with legacy protocols that still reference it, never for new signatures.

It is weaker than MD5, not merely as weak: collisions are findable by hand in well under a
second, and MD4 is even non-collision-resistant against the far cheaper attacks MD5 resists.
The one reason it is here is that NTLM/EAP-MSCHAPv2 define the NT hash as MD4 of the
UTF-16LE password, so a client that must speak those protocols has no alternative.

## Methods

### `MD4()`

Constructs an MD4 hasher, ready to accept input.

### `void reset() override`

Resets the MD4 context to its initial state.

### `size_t push(const SReadOnlyByteSpan& buf) override`

Pushes data into the MD4 context for hashing.

- **`buf`** --- The input data to be hashed.

**Returns:** The number of bytes processed.

### `bool finish(const SByteSpan& out) override`

Finalizes the MD4 hash computation and writes the result to the output buffer.

- **`out`** --- The output buffer to store the hash result (at least byteWidth() bytes).

**Returns:** True if the hash was successfully finalized, false otherwise.

## Nested types

- `struct MD4::Context` --- Internal state for MD4 computation.

## Example

Derives the NTLM/EAP-MSCHAPv2 NT hash, which is MD4 of the UTF-16LE password. That protocol requirement is the only reason MD4 is in this library; nothing new should hash with it.

```cpp
// given: const SReadOnlyByteSpan& passwordUtf16le, SByteSpan ntHash
if (ntHash.size < 16) {
    return;
}

MD4 hasher;
hasher.push(passwordUtf16le);
if (!hasher.finish(ntHash)) {
    return;
}

// The NT hash is a password equivalent -- anything that can replay it can authenticate --
// so treat it as key material and clear it rather than letting it fall out of scope.
CSecure::zero(SByteSpan(ntHash.data, 16));
```

---

*Reference generated from [`certpp/crypto/hashers/md4.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hashers/md4.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

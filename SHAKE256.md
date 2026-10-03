# SHAKE256

`#include <certpp/crypto/hashers/shake256.hpp>` --- `certpp::crypto` --- implements `IHasher`

SHAKE256, the 256-bit-security extendable-output function from the Keccak/SHA-3 family
(FIPS 202). Unlike this library's other IHasher implementations, SHAKE is a genuine XOF:
its output length isn't fixed by the algorithm, so it's fixed by the constructor argument
instead (matching IHasher::byteWidth()'s existing "one fixed size per instance" contract).
Needed by Ed448 (RFC 8032), which uses SHAKE256(x, 114) everywhere Ed25519 uses SHA-512.

## Methods

### `explicit SHAKE256(size_t outputBytes = 32)`

Constructs a SHAKE256 hasher, ready to accept input.

- **`outputBytes`** --- The number of output bytes finish() will produce.

### `void reset() override`

Resets the SHAKE256 context to its initial state.

### `size_t push(const SReadOnlyByteSpan& buf) override`

Pushes data into the SHAKE256 context for absorption.

- **`buf`** --- The input data to be hashed.

**Returns:** The number of bytes processed.

### `bool finish(const SByteSpan& out) override`

Finalizes absorption (applying the SHAKE domain-separated padding) and squeezes
byteWidth() bytes of output -- the first byteWidth() bytes of this instance's output
stream. Squeezes from a copy of the sponge state, so it may be called more than once
and returns the same bytes every time.

- **`out`** --- The output buffer to store the result (at least byteWidth() bytes).

**Returns:** True if the output was successfully produced, false otherwise.

### `bool squeeze(const SByteSpan& out)`

Squeezes the next out.size bytes of this instance's output stream, advancing the sponge
-- the genuine extendable-output interface, for a caller that needs an arbitrary and
possibly unbounded amount of output rather than the one fixed length byteWidth() fixes.
Finalizes absorption on the first call, exactly as finish() does, so push() is rejected
afterwards.

Successive calls continue where the previous one stopped, so squeezing n bytes in any
combination of chunk sizes yields the same n bytes. byteWidth() does not constrain it.
FIPS 203/204 need this: their rejection samplers read from a SHAKE stream until enough
candidates are accepted, with no length known in advance.

Do not interleave this with finish(). finish() always reports the stream's first
byteWidth() bytes and deliberately leaves this cursor alone, so calling it after
squeeze() has advanced the sponge returns continuation bytes rather than the first
ones. Pick one of the two per instance.

- **`out`** --- The output buffer; exactly out.size bytes are written.

**Returns:** True if the output was successfully produced, false otherwise.

## Nested types

- `struct SHAKE256::Context` --- Internal state for SHAKE256 computation.

## Example

Produces the 114-byte hash Ed448 (RFC 8032) uses everywhere Ed25519 uses SHA-512. The output length is this instance's constructor argument, not a constant of the algorithm.

```cpp
// given: const SReadOnlyByteSpan& privateKey
SHAKE256 xof(114);

if (xof.push(privateKey) != privateKey.size) {
    return;
}

uint8_t wide[114];
SByteSpan out(wide, sizeof(wide));
if (!xof.finish(out)) {
    return;
}

// All 114 bytes are filled, because byteWidth() is 114 -- the default SHAKE256() would
// have written 32 of them and left the rest alone. finish() squeezes from a copy of the
// sponge, so it hands back these same bytes however often it is called; squeeze() is the
// call for going further into the stream.
CSecure::zero(out);
```

---

*Reference generated from [`certpp/crypto/hashers/shake256.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hashers/shake256.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

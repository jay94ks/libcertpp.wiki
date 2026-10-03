# SHAKE128

`#include <certpp/crypto/hashers/shake128.hpp>` --- `certpp::crypto` --- implements `IHasher`

SHAKE128, the 128-bit-security extendable-output function from the Keccak/SHA-3 family
(FIPS 202). Unlike this library's other IHasher implementations, SHAKE is a genuine XOF:
its output length isn't fixed by the algorithm, so it's fixed by the constructor argument
instead (matching IHasher::byteWidth()'s existing "one fixed size per instance" contract).
Identical in every respect to SHAKE256 (same sponge construction, same domain-separated
padding) except for its rate/capacity split -- see SHAKE256's own doc comment for why that
means both implementations share the Keccak-f[1600] permutation itself (KeccakCore,
src/crypto/hashers/) rather than duplicating it.

## Methods

### `explicit SHAKE128(size_t outputBytes = 32)`

Constructs a SHAKE128 hasher, ready to accept input.

- **`outputBytes`** --- The number of output bytes finish() will produce.

### `void reset() override`

Resets the SHAKE128 context to its initial state.

### `size_t push(const SReadOnlyByteSpan& buf) override`

Pushes data into the SHAKE128 context for absorption.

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

- `struct SHAKE128::Context` --- Internal state for SHAKE128 computation.

## Example

Runs a rejection sampler off SHAKE128's output stream with squeeze(), the call that makes this a genuine XOF: it continues where the last call stopped and byteWidth() does not cap it.

```cpp
// given: const SReadOnlyByteSpan& seed, SByteSpan samples
SHAKE128 xof;
if (xof.push(seed) != seed.size) {
    return;
}

size_t filled = 0;
while (filled < samples.size) {
    uint8_t candidate = 0;
    if (!xof.squeeze(SByteSpan(&candidate, 1))) {
        return;
    }

    // Draw a uniform 0..239 by discarding the 16 values that would bias it, rather than
    // reducing them -- which is the shape FIPS 203's and FIPS 204's samplers need, and
    // the reason squeeze() exists: how many bytes that takes is not known in advance.
    if (candidate < 240) {
        samples.data[filled++] = candidate;
    }
}

// Do not call finish() on this instance now. It reports the stream's first byteWidth()
// bytes and deliberately ignores squeeze()'s cursor, so the two interleaved give output
// that overlaps itself. Pick one of them per instance.
```

---

*Reference generated from [`certpp/crypto/hashers/shake128.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hashers/shake128.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

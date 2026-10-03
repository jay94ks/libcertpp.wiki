# CDjb

`#include <certpp/utils/djb.hpp>` --- `certpp`

Djb hash function utility class.
Provides a static method to compute the Djb hash for a given span of bytes or characters.

## Constants

- `static constexpr SDjbValue SEED = 5381` --- The initial seed value for the Djb hash function.

## Methods

### `static inline SDjbValue combine(SDjbValue hash1, SDjbValue hash2)`

Combines two Djb hash values into a single hash value.

- **`hash1`** --- The first hash value.
- **`hash2`** --- The second hash value.

**Returns:** The combined Djb hash value.

### `static SDjbValue compute(SDjbValue hash, TReadOnlySpan<uint8_t> span)`

Computes the Djb hash for the given span of bytes, starting from the specified hash.

- **`hash`** --- The partial hash value to start from.
- **`span`** --- The span of bytes to hash.

**Returns:** The computed Djb hash value.

### `static inline SDjbValue compute(TReadOnlySpan<uint8_t> span)`

Computes the Djb hash for the given span of bytes.

- **`span`** --- The span of bytes to hash.

**Returns:** The computed Djb hash value.

### `static SDjbValue computeAsUpper(SDjbValue hash, TReadOnlySpan<char> span)`

Computes the Djb hash for the given span of characters in a case-insensitive manner
by converting them to uppercase, starting from the specified hash.

- **`hash`** --- The partial hash value to start from.
- **`span`** --- The span of characters to hash.

**Returns:** The computed Djb hash value.

### `static inline SDjbValue computeAsUpper(TReadOnlySpan<char> span)`

Computes the Djb hash for the given span of characters in a case-insensitive manner
by converting them to uppercase.

- **`span`** --- The span of characters to hash.

**Returns:** The computed Djb hash value.

### `static SDjbValue computeAsLower(SDjbValue hash, TReadOnlySpan<char> span)`

Computes the Djb hash for the given span of characters in a case-insensitive manner
by converting them to lowercase, starting from the specified hash.

- **`hash`** --- The partial hash value to start from.
- **`span`** --- The span of characters to hash.

**Returns:** The computed Djb hash value.

### `static inline SDjbValue computeAsLower(TReadOnlySpan<char> span)`

Computes the Djb hash for the given span of characters in a case-insensitive manner
by converting them to lowercase.

- **`span`** --- The span of characters to hash.

**Returns:** The computed Djb hash value.

## Example

The fast non-cryptographic hash the library uses to short-circuit CName comparison: unequal hashes settle it in one integer compare, and only equal ones go on to compare bytes. Never for a security decision -- it is deliberately not one of crypto's hashers.

```cpp
// given: const CString& key, SReadOnlyByteSpan blob
if (key.empty() || blob.size < 2) {
    return;
}

// computeAsLower()/computeAsUpper() fold case so a case-insensitive key hashes alike, but
// they are two different functions: pick one per table and keep to it.
const SDjbValue folded = CDjb::computeAsLower(key.toSpan());

// combine() folds two finished hashes into one.
const SDjbValue pair = CDjb::combine(folded, CDjb::compute(blob));

// compute(hash, span) instead continues one hash over more data, for input arriving in
// pieces; the one-argument overload is just compute(SEED, span).
const size_t half = blob.size / 2;
SDjbValue running = CDjb::compute(CDjb::SEED, blob.slice(0, half));
running = CDjb::compute(running, blob.slice(half));

if (CDjb::combine(folded, running) != pair) {
    return;   // chunked and one-shot agree, which is what makes streaming safe
}
```

---

*Reference generated from [`certpp/utils/djb.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/utils/djb.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

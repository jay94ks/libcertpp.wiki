# CBase64

`#include <certpp/utils/base64.hpp>` --- `certpp`

A utility class for Base64 encoding and decoding.

## Methods

### `CBase64(EBase64Mode mode)`

Constructs a CBase64 object with the specified mode.

- **`mode`** --- The mode for Base64 encoding or decoding.

### `~CBase64()`

### `CBase64(const CBase64&) = delete`

### `CBase64(CBase64&&) = delete`

### `CBase64& operator=(const CBase64&) = delete`

### `CBase64& operator=(CBase64&&) = delete`

### `inline void reset(EBase64Mode mode)`

Resets the Base64 encoder or decoder to its initial state and sets the mode.

- **`mode`** --- The mode for Base64 encoding or decoding.

### `inline void reset()`

Resets the Base64 encoder or decoder to its initial state.

### `inline EBase64Mode mode() const`

Gets the current mode of the Base64 encoder or decoder.

**Returns:** The current Base64 mode.

### `inline ERetCode state() const`

Gets the current state of the Base64 encoder or decoder.

**Returns:** The current result code.

### `size_t push(const SReadOnlyByteSpan& in, const SByteSpan& out)`

Pushes data into the Base64 encoder or decoder.

- **`in`** --- The input data span.
- **`out`** --- The output data span.

**Returns:** The number of bytes processed.

### `size_t finish(SByteSpan& out)`

Finishes the Base64 encoding or decoding process.

- **`out`** --- The output data span.

**Returns:** The number of bytes processed. @note Call this repeatedly when this did not return zero.

### `static bool encode(CString& out, const SReadOnlyByteSpan& in, bool breakLines = false)`

Encodes the input data and writes it to the specified output string.

- **`in`** --- The input data span.
- **`out`** --- The output string.
- **`breakLines`** --- Whether to insert line breaks in the output.

**Returns:** True if the encoding was successful, false otherwise.

### `static bool decode(CBuffer& out, const CString& in)`

Decodes the input data and writes it to the specified output buffer.

- **`out`** --- The output buffer.
- **`in`** --- The input string.

**Returns:** True if the decoding was successful, false otherwise.

## Example

Streams bytes through the incremental Base64 encoder. finish() may need more than one call: it returns how many bytes it produced, and a non-zero return means there may be more, so it has to be drained in a loop before the output is complete.

```cpp
// given: SReadOnlyByteSpan der
CBase64 b64(EB64M_ENCODE_BR);

uint8_t out[4096];
SByteSpan whole(out, sizeof(out));

size_t total = b64.push(der, whole);
if (b64.state() != ERET_OK) {
    return;   // ERET_NOSPC means `whole` was too small; retrying bigger works, no reset()
}

size_t more = 0;
do {
    SByteSpan tail(out + total, sizeof(out) - total);
    more = b64.finish(tail);
    total += more;
} while (more > 0);

if (b64.state() != ERET_OK) {
    return;
}

CString pem(reinterpret_cast<const char*>(out), total);
```

---

*Reference generated from [`certpp/utils/base64.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/utils/base64.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

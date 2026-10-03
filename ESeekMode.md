# ESeekMode

`#include <certpp/io/stream.hpp>` --- `certpp`

Seek mode for input/output streams.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `ESEEK_SET` | `0` |  |
| `ESEEK_CUR` |  |  |
| `ESEEK_END` |  |  |

## Example

Selects what a seek() offset is measured from. ESEEK_END with a negative offset reads a trailer without first asking for the stream's length; every mode clamps into [0, length] rather than parking the position out of range.

```cpp
// given: const IStreamPtr& stream
if (!stream || (stream->capabilities() & ESTREAM_SEEK) == 0) {
    return;
}

if (stream->seek(-4, ESEEK_END) != ERET_OK) {
    return;
}

uint8_t trailer[4] = {};
if (stream->read(trailer, sizeof(trailer)) != sizeof(trailer)) {
    return;
}

// ESEEK_CUR is relative to where that read left the position, so this re-reads the same
// four bytes; ESEEK_SET would be relative to the start.
if (stream->seek(-4, ESEEK_CUR) != ERET_OK) {
    return;
}
```

---

*Reference generated from [`certpp/io/stream.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/io/stream.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# CHex

`#include <certpp/utils/hex.hpp>` --- `certpp`

Hex string decoding. A hex string may optionally be "0x"/"0X"-prefixed; an odd number of
digits is treated as if left-padded with one more '0' (so "abc" decodes the same as
"0abc"). Lives under utils/ since it's generic text/byte conversion, not tied to any one
algorithm -- CBigNum::fromHex()/CGf2m::fromHex() are both thin wrappers over this.

## Methods

### `static bool decode(const char* hex, TArray<uint8_t>& out)`

Decodes a hex string into raw bytes, most-significant digit pair first.

- **`hex`** --- The hex string to decode.
- **`out`** --- Receives the decoded bytes, replacing any content it previously held.

**Returns:** true if hex was well-formed (every character after an optional "0x"/"0X" prefix is a hex digit); false otherwise (out is left unchanged).

## Example

Decodes a hex string into bytes. The "0x" prefix is optional and an odd digit count is treated as left-padded with one '0', so "abc" and "0abc" decode identically -- meaning a string that lost a digit decodes successfully with every byte shifted. Check the length you expected.

```cpp
// given: const char* digits, SReadOnlyByteSpan expectedKeyId
TArray<uint8_t> bytes;
if (!CHex::decode(digits, bytes)) {
    return;   // a character outside [0-9a-fA-F]; bytes is left untouched
}

if (bytes.size() != 20) {
    return;   // a SHA-1 key identifier: an odd-length input would not have failed above
}

SReadOnlyByteSpan keyId(bytes.begin(), bytes.size());
if (!keyId.sequencialEqual(expectedKeyId)) {
    return;   // content comparison; operator== here would compare pointers instead
}
```

---

*Reference generated from [`certpp/utils/hex.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/utils/hex.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

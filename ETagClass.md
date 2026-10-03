# ETagClass

`#include <certpp/asn1/tag.hpp>` --- `certpp::asn1`

Represents the different classes of ASN.1 tags.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `EATAG_INVALID` | `0xFF` | Invalid tag. |
| `EATAG_UNIVERSAL` | `0` |  |
| `EATAG_APPLICATION` | `1u << 6` |  |
| `EATAG_CONTEXT_SPECIFIC` | `1u << 7` |  |
| `EATAG_PRIVATE` | `(EATAG_APPLICATION | EATAG_CONTEXT_SPECIFIC)` |  |

## Example

Wraps an already-encoded value in a `[0] EXPLICIT` tag. The class is a constructor argument and cannot be inferred from the number: tag number 0 means an end-of-contents marker under EATAG_UNIVERSAL and the first context-specific field of the enclosing SEQUENCE under this one.

```cpp
// given: const IStreamPtr& out, SReadOnlyByteSpan inner
CTag explicitZero(EATAG_CONTEXT_SPECIFIC, 0, true);
if (!explicitZero) {
    return;
}

CWriter writer(out, EAENC_DER);
if (!writer.writeElement(explicitZero, inner)) {
    return;
}

// An IMPLICIT [0] over a primitive value is the same class with the constructed bit cleared.
const CTag implicitZero = explicitZero.asPrimitive();
if (implicitZero.tagClass() != EATAG_CONTEXT_SPECIFIC) {
    return;
}
```

---

*Reference generated from [`certpp/asn1/tag.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/asn1/tag.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# SGf2mField

`#include <certpp/utils/gf2m.hpp>` --- `certpp`

A binary field GF(2^m)'s domain parameters: its degree m and the reduction polynomial
f(x) = x^m + x^(terms[0]) + ... + x^(terms[termCount-1]) + 1 elements are reduced modulo
(a trinomial has termCount == 1, a pentanomial termCount == 3 -- every NIST binary curve
field uses one or the other).

## Fields

- `size_t m`
- `size_t termCount` --- < The field's degree (163/233/283/409/571 for this library's known fields).
- `size_t terms[3]` --- < The number of middle terms in the reduction polynomial (1 or 3).

## Example

The degree m plus the reduction polynomial x^m + x^terms[0] + ... + 1. knownField() copies the value out, which is right for reading these numbers -- but a CGf2m built from it keeps a pointer to it, so for that use CGf2m::knownFieldPtr() instead.

```cpp
SGf2mField field;
if (!CGf2m::knownField(EGF2M_M571, field)) {
    return;
}

// termCount is 1 for a trinomial and 3 for a pentanomial; only that many entries of terms[]
// carry anything, and reading the rest reads whatever was left there.
if (field.termCount != 1 && field.termCount != 3) {
    return;
}

for (size_t i = 0; i < field.termCount; ++i) {
    if (field.terms[i] == 0 || field.terms[i] >= field.m) {
        return;   // 0 < terms[i] < m always holds for a known field
    }
}

const size_t width = (field.m + 7) / 8;   // 72 bytes for GF(2^571)
if (width > CGf2m::LIMB_COUNT * sizeof(uint64_t)) {
    return;
}
```

---

*Reference generated from [`certpp/utils/gf2m.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/utils/gf2m.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

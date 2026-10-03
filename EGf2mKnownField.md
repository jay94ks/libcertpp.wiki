# EGf2mKnownField

`#include <certpp/utils/gf2m.hpp>` --- `certpp`

The known GF(2^m) fields CGf2m::knownField() can retrieve by identifier, in the same
order they're defined in CGf2m::_knownFields. Each field is shared by a "B" (random) and
"K" (Koblitz) NIST binary curve of the same m -- the field itself doesn't depend on the
curve equation, only on m and the reduction polynomial.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `EGF2M_UNKNOWN` | `0` | Not a valid field identifier. |
| `EGF2M_M163` |  | GF(2^163), shared by B-163/K-163. |
| `EGF2M_M233` |  | GF(2^233), shared by B-233/K-233. |
| `EGF2M_M283` |  | GF(2^283), shared by B-283/K-283. |
| `EGF2M_M409` |  | GF(2^409), shared by B-409/K-409. |
| `EGF2M_M571` |  | GF(2^571), shared by B-571/K-571. |
| `EGF2M_MAX` |  | Sentinel value representing the maximum known field ID. |

## Example

Names one of the five binary fields this library defines. The "B" (random) and "K" (Koblitz) curve of a given size share a field, so EGF2M_M233 covers both B-233 and K-233: the identifier picks m and the reduction polynomial, not a curve equation.

```cpp
// given: EGf2mKnownField which
if (which <= EGF2M_UNKNOWN || which >= EGF2M_MAX) {
    return;   // EGF2M_UNKNOWN and EGF2M_MAX are sentinels, not fields
}

const SGf2mField* field = CGf2m::knownFieldPtr(which);
if (!field) {
    return;
}

CGf2m one(*field, 1);
CGf2m squared = one;
squared.square();

if (squared != one) {
    return;   // 1^2 == 1 in every one of them
}
```

---

*Reference generated from [`certpp/utils/gf2m.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/utils/gf2m.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

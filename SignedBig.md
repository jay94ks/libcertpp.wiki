# SignedBig

`#include <certpp/utils/bignum.hpp>` --- `certpp`

A signed magnitude used only by CBigNum::modInverse()'s extended-Euclidean bookkeeping
(the Bezout coefficients can go negative, even though CBigNum itself never does) -- an
implementation detail of bignum.cpp, not part of the public API proper, but declared here
(rather than private-nested inside CBigNum) since a CBigNum-valued member can't be nested
inside CBigNum itself.

## Fields

- `CBigNum mag`
- `bool neg`

## Example

A magnitude plus a sign flag, for the one thing CBigNum cannot represent. CBigNum is unsigned and its sub() requires the operand to be no larger, so a difference that may come out either way is carried as a magnitude and a bool.

```cpp
// given: const CBigNum& a, const CBigNum& b
SignedBig diff;

if (a.compare(b) >= 0) {
    diff.mag = a;        // copy first: sub() mutates the value it is called on
    diff.mag.sub(b);
    diff.neg = false;
} else {
    diff.mag = b;
    diff.mag.sub(a);
    diff.neg = true;
}

if (diff.mag.isZero()) {
    diff.neg = false;    // there is only one zero; keep the sign canonical
}
```

---

*Reference generated from [`certpp/utils/bignum.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/utils/bignum.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

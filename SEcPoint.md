# SEcPoint

`#include <certpp/crypto/eccurve.hpp>` --- `certpp::crypto`

A point on a short Weierstrass curve (y^2 = x^3 + a*x + b mod p), in affine coordinates.
The point at infinity (the group identity) is represented by infinity=true, with x/y left
at their default-constructed value (zero).

## Fields

- `CBigNum x`
- `CBigNum y` --- < The point's x-coordinate; meaningless if infinity is true.
- `bool infinity` --- < The point's y-coordinate; meaningless if infinity is true.

## Methods

### `SEcPoint()`

Default constructor; the point at infinity.

### `SEcPoint(CBigNum x, CBigNum y)`

Constructs a finite point.

- **`x`** --- The point's x-coordinate.
- **`y`** --- The point's y-coordinate.

### `inline bool equals(const SEcPoint& other) const`

- **`other`** --- The other point to compare with.

**Returns:** true if both points are the point at infinity, or both are the same finite point.

## Example

A default-constructed SEcPoint is the point at infinity -- the group identity -- not (0, 0), and its x/y are meaningless while infinity is true. equals() knows that, so an identity only ever matches another identity.

```cpp
// given: const crypto::CEcCurve& curve
crypto::SEcPoint identity;
if (!identity.infinity) {
    return;
}

crypto::SEcPoint doubled = curve.doublePoint(curve.g);
if (!doubled.equals(curve.add(curve.g, curve.g))) {
    return;
}

// Adding the identity is a no-op, as the group law requires.
if (!curve.add(doubled, identity).equals(doubled)) {
    return;
}

if (!curve.isOnCurve(doubled)) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/eccurve.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/eccurve.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# SEc2Point

`#include <certpp/crypto/ec2curve.hpp>` --- `certpp::crypto`

A point on a binary curve (y^2 + x*y = x^3 + a*x^2 + b over GF(2^m)), in affine
coordinates. The point at infinity (the group identity) is represented by infinity=true,
with x/y left at their default-constructed value.

## Fields

- `CGf2m x`
- `CGf2m y` --- < The point's x-coordinate; meaningless if infinity is true.
- `bool infinity` --- < The point's y-coordinate; meaningless if infinity is true.

## Methods

### `SEc2Point()`

Default constructor; the point at infinity.

### `SEc2Point(CGf2m x, CGf2m y)`

Constructs a finite point.

- **`x`** --- The point's x-coordinate.
- **`y`** --- The point's y-coordinate.

### `inline bool equals(const SEc2Point& other) const`

- **`other`** --- The other point to compare with.

**Returns:** true if both points are the point at infinity, or both are the same finite point.

## Example

A default-constructed SEc2Point is the point at infinity, with x/y meaningless until infinity is false. The coordinates are CGf2m field elements, not CBigNum: a binary curve's group law shares no formula with a prime curve's, and the two coordinate types do not convert.

```cpp
// given: const crypto::CEc2Curve& curve
crypto::SEc2Point identity;
if (!identity.infinity) {
    return;
}

crypto::SEc2Point doubled = curve.doublePoint(curve.g);
if (!doubled.equals(curve.add(curve.g, curve.g))) {
    return;
}

if (!curve.add(doubled, identity).equals(doubled)) {
    return;
}

// CGf2m's arithmetic mutates in place, so copy a coordinate before reusing the original.
CGf2m sum = doubled.x;
sum.add(doubled.y);
if (sum.isZero()) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/ec2curve.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/ec2curve.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

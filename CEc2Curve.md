# CEc2Curve

`#include <certpp/crypto/ec2curve.hpp>` --- `certpp::crypto`

A binary curve's domain parameters (y^2 + x*y = x^3 + a*x^2 + b over GF(2^m)), plus its
base point g and subgroup order n. The prime-field counterpart of CEcCurve -- see that
class's doc comment for the shared reasoning (public rather than a src/-only
implementation detail; affine, non-constant-time, correctness/simplicity over
performance) -- but over a binary field, so an entirely different group law (no formula
is shared with CEcCurve).

Unlike CEcCurve (whose CBigNum-valued a/b/n/g are owned by value, since each prime-field
curve's parameters are unique to it), a CEc2Curve's `field` is always one of CGf2m's five
shared static singletons -- a "B" and "K" curve of the same bit size use the identical
field, only a/b/g/n differ -- so `field` is a non-owning pointer, exactly like CGf2m's own
field pointer (see its doc comment for why this doesn't carry the dangling-pointer risk
CEcdsa's key classes had to fix). Cofactor h (1 for the prime-field curves this library
ships, so not tracked there) is 2 or 4 for these curves, but isn't tracked separately
either: it only matters for key generation's scalar range and is folded into the
scalar-generation logic in crypto/asyms/, not the curve's own domain parameters.

## Fields

- `const SGf2mField* field`
- `CGf2m a` --- < The GF(2^m) field this curve is defined over (a program-lifetime singleton; see class doc comment).
- `CGf2m b` --- < Curve coefficient a.
- `CBigNum n` --- < Curve coefficient b.
- `SEc2Point g` --- < The base point's subgroup order.

## Methods

### `CEc2Curve()`

Default constructor; an invalid curve with a null field. Only meaningful once filled
in via knownCurves() or copy-assigned from a properly constructed instance.

### `CEc2Curve( EGf2mKnownField fieldId, const char* aHex, const char* bHex, const char* gxHex, const char* gyHex, const char* nHex )`

- **`fieldId`** --- The known GF(2^m) field this curve is defined over.
- **`aHex`** --- Curve coefficient a, as a hex string (with or without a leading "0x").
- **`bHex`** --- Curve coefficient b, as a hex string.
- **`gxHex`** --- Base point G's x-coordinate, as a hex string.
- **`gyHex`** --- Base point G's y-coordinate, as a hex string.
- **`nHex`** --- Subgroup order n, as a hex string.

### `static EAsymmetrics identify(EEc2KnownCurves which)`

Maps a known binary curve identifier to the EAsymmetrics identifying it -- see
CEcCurve::identify()'s own doc comment for why this is an explicit switch (CEcdsa2's
own constructor calls this to set its _which).

- **`which`** --- The known curve identifier.

**Returns:** The corresponding EAsymmetrics; EASYM_B163 for an identifier not among the known curves (unreachable for a validly-constructed CEcdsa2).

### `static inline bool knownCurves(EEc2KnownCurves curve, CEc2Curve& out)`

Retrieves a known curve by its enum identifier.

- **`curve`** --- The known curve identifier.
- **`out`** --- Receives the corresponding CEc2Curve instance.

**Returns:** true if curve was a valid, known identifier; false otherwise (out is left unchanged).

### `size_t fieldByteLen() const`

**Returns:** The width, in bytes, of one field element (ceil(field->m / 8)) -- the fixed width the uncompressed point encoding pads x/y coordinates to.

### `bool isOnCurve(const SEc2Point& pt) const`

- **`pt`** --- The point to test.

**Returns:** true if pt satisfies the curve equation (the point at infinity trivially does).

### `SEc2Point add(const SEc2Point& p1, const SEc2Point& p2) const`

- **`p1`** --- One point.
- **`p2`** --- The other point.

**Returns:** p1 + p2, per the curve's group law.

### `SEc2Point doublePoint(const SEc2Point& pt) const`

- **`pt`** --- The point to double.

**Returns:** pt + pt, per the curve's group law.

### `SEc2Point scalarMul(const SEc2Point& pt, const CBigNum& k) const`

Computes k*pt via MSB-first double-and-add.

- **`pt`** --- The point to multiply.
- **`k`** --- The scalar to multiply by.

**Returns:** k*pt.

### `SEc2Point scalarMulBase(const CBigNum& k) const`

Computes k*g (the base point specifically, not an arbitrary point) -- see
CEcCurve::scalarMulBase()'s identical doc comment (eccurve.hpp) for the full
rationale, which applies here unchanged.

- **`k`** --- The scalar to multiply g by.

**Returns:** k*g.

### `bool encodePoint(const SEc2Point& pt, TArray<uint8_t>& out) const`

Encodes pt in SEC1 form: a single 0x00 byte for the point at infinity, otherwise
0x04 || X || Y with X/Y padded to fieldByteLen() bytes each (uncompressed form).

- **`pt`** --- The point to encode.
- **`out`** --- The destination array, replacing any content it previously held.

**Returns:** true on success; false on failure.

### `bool decodePoint(SReadOnlyByteSpan data, SEc2Point& out) const`

Decodes a SEC1-encoded point (see encodePoint()), validating it lies on the curve.

- **`data`** --- The SEC1-encoded point.
- **`out`** --- Receives the decoded point.

**Returns:** true if data was a well-formed, on-curve point; false otherwise.

## Nested types

- `struct CEc2Curve::EC2PointLD`

## Example

Copies out a binary curve's parameters and multiplies its base point by a scalar. scalarMulBase() caches a table of small multiples of g inside the instance, so keep one curve around and reuse it instead of fetching a fresh copy per operation.

```cpp
// given: const CBigNum& scalar
crypto::CEc2Curve curve;
if (!crypto::CEc2Curve::knownCurves(crypto::ECURVE2_B163, curve)) {
    return;
}

crypto::SEc2Point point = curve.scalarMulBase(scalar);
if (point.infinity || !curve.isOnCurve(point)) {
    return;
}

TArray<uint8_t> encoded;
if (!curve.encodePoint(point, encoded)) {
    return;
}

// encoded is 0x04 || X || Y, each coordinate padded out to curve.fieldByteLen() bytes.
if (encoded.size() != 1 + curve.fieldByteLen() * 2) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/ec2curve.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/ec2curve.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

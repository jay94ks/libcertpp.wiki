# CEcCurve

`#include <certpp/crypto/eccurve.hpp>` --- `certpp::crypto`

A short Weierstrass curve's domain parameters (y^2 = x^3 + a*x + b mod p), plus its base
point g and subgroup order n (the cofactor isn't tracked separately: it's 1 for every
NIST/Brainpool curve this library ships, and the two GOST parameter sets where it's 4 --
ECURVE_GOST256A and ECURVE_GOST512C -- need it only for the VKO key agreement this
library doesn't implement, not for signing). Backs the P256/P384/P521 concrete IAsymmetric
implementations, each of which owns one static CEcCurve instance describing its specific
curve; public rather than a src/-only implementation detail since the underlying group
arithmetic isn't tied to any one algorithm (matching CBigNum's own reasoning).

All arithmetic is affine (no projective-coordinate optimization to avoid a modular
inversion per point operation) and branches directly on scalar bits in scalarMul()'s
double-and-add loop -- correctness and simplicity over performance/timing-side-channel
hardening, consistent with this library's early-stage priorities (schoolbook CBigNum
arithmetic already isn't constant-time either).

## Fields

- `CBigNum p`
- `CBigNum a` --- < The field prime.
- `CBigNum b` --- < Curve coefficient a.
- `CBigNum n` --- < Curve coefficient b.
- `SEcPoint g` --- < The base point's subgroup order.

## Methods

### `CEcCurve() = default`

Default constructor; a zero-valued, invalid curve. Only meaningful once filled in via
knownCurves() or copy-assigned from a properly constructed instance.

### `CEcCurve( const char* pHex, const char* aHex, const char* bHex, const char* gxHex, const char* gyHex, const char* nHex )`

- **`pHex`** --- Field prime p, as a hex string (with or without a leading "0x").
- **`aHex`** --- Curve coefficient a, as a hex string.
- **`bHex`** --- Curve coefficient b, as a hex string.
- **`gxHex`** --- Base point G's x-coordinate, as a hex string.
- **`gyHex`** --- Base point G's y-coordinate, as a hex string.
- **`nHex`** --- Subgroup order n, as a hex string.

### `static EAsymmetrics identify(EEcKnownCurves which)`

Maps a known curve identifier to the EAsymmetrics identifying it -- CEcCurve itself
carries only domain parameters (p, a, b, n, g), no identity, so this is the one place
that connection is made (CEcdsa's own constructor calls this to set its _which).
Written as an explicit switch, not ordinal arithmetic between the two
(differently-ordered) enums, so a future reordering of either can't silently miswire
this.

- **`which`** --- The known curve identifier.

**Returns:** The corresponding EAsymmetrics; EASYM_P256 for an identifier not among the known curves (unreachable for a validly-constructed CEcdsa).

### `static inline bool knownCurves(EEcKnownCurves curve, CEcCurve& out)`

Retrieves a known curve by its enum identifier.

- **`curve`** --- The known curve identifier.
- **`out`** --- Receives the corresponding CEcCurve instance.

**Returns:** true if curve was a valid, known identifier; false otherwise (out is left unchanged).

### `size_t fieldByteLen() const`

**Returns:** The width, in bytes, of one field element (ceil(bitLength(p) / 8)) -- the fixed width SEC1 point encoding pads x/y coordinates to.

### `bool isOnCurve(const SEcPoint& pt) const`

- **`pt`** --- The point to test.

**Returns:** true if pt satisfies the curve equation (the point at infinity trivially does).

### `SEcPoint add(const SEcPoint& p1, const SEcPoint& p2) const`

- **`p1`** --- One point.
- **`p2`** --- The other point.

**Returns:** p1 + p2, per the curve's group law.

### `SEcPoint doublePoint(const SEcPoint& pt) const`

- **`pt`** --- The point to double.

**Returns:** pt + pt, per the curve's group law.

### `SEcPoint scalarMul(const SEcPoint& pt, const CBigNum& k) const`

Computes k*pt via MSB-first double-and-add.

- **`pt`** --- The point to multiply.
- **`k`** --- The scalar to multiply by.

**Returns:** k*pt.

### `SEcPoint scalarMulBase(const CBigNum& k) const`

Computes k*g (the base point specifically, not an arbitrary point) via a windowed
method over a table of small multiples of g, built lazily on first call and cached in
this instance (see _baseTable's own comment) -- faster than scalarMul(g, k) for
repeated calls against the same CEcCurve instance (or a copy descended from an
already-warmed one), such as every ECDSA sign()/verify() call's k*g/u1*g term. Not
meaningfully faster for a single one-off call, and not applicable to a caller-supplied
arbitrary point (e.g. the other party's public key in verify()'s u2*Q term) -- use
scalarMul() for that.

- **`k`** --- The scalar to multiply g by.

**Returns:** k*g.

### `bool encodePoint(const SEcPoint& pt, TArray<uint8_t>& out) const`

Encodes pt in SEC1 form: a single 0x00 byte for the point at infinity, otherwise
0x04 || X || Y with X/Y padded to fieldByteLen() bytes each (uncompressed form).

- **`pt`** --- The point to encode.
- **`out`** --- The destination array, replacing any content it previously held.

**Returns:** true on success; false on failure.

### `bool decodePoint(SReadOnlyByteSpan data, SEcPoint& out) const`

Decodes a SEC1-encoded point (see encodePoint()), validating it lies on the curve.

- **`data`** --- The SEC1-encoded point.
- **`out`** --- Receives the decoded point.

**Returns:** true if data was a well-formed, on-curve point; false otherwise.

## Nested types

- `struct CEcCurve::ECPointJac`

## Example

Copies out a named curve's parameters and validates a peer's SEC1 point against them -- decodePoint() rejects anything off the curve or outside the subgroup. The arithmetic here is not constant-time, so prefer X25519 for an online handshake wherever the protocol lets you.

```cpp
// given: const SReadOnlyByteSpan& sec1Point
crypto::CEcCurve curve;
if (!crypto::CEcCurve::knownCurves(crypto::ECURVE_P256, curve)) {
    return;
}

crypto::SEcPoint peer;
if (!curve.decodePoint(sec1Point, peer)) {
    return; // malformed, off-curve, or in the wrong subgroup
}

TArray<uint8_t> encoded;
if (!curve.encodePoint(peer, encoded)) {
    return;
}

// Each coordinate is padded to fieldByteLen(), so an uncompressed point is a fixed width.
if (encoded.size() != 1 + curve.fieldByteLen() * 2) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/eccurve.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/eccurve.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

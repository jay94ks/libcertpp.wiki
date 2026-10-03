# CGf2m

`#include <certpp/utils/gf2m.hpp>` --- `certpp`

An element of a binary field GF(2^m), in polynomial basis. Fixed-capacity (covers m up to
576 bits, enough for every field this library defines up to GF(2^571)) rather than
arbitrary-precision like CBigNum: unlike an integer, a field element's width never grows
past its field's fixed m, so there's no canonicalization/growth logic to get right.

Addition is XOR (also serves as subtraction, since characteristic-2 fields have a - b ==
a + b); multiplication is carry-less polynomial multiplication followed by reduction
modulo the field's reduction polynomial; inversion is the binary extended Euclidean
algorithm over GF(2)[x]. There is no ordering (<, > are meaningless over a field) and no
constant-time hardening, matching this library's existing CBigNum/CEcCurve stance of
correctness/simplicity over performance and side-channel resistance.

A CGf2m doesn't own its SGf2mField -- it stores a non-owning pointer to one, always a
`static const` singleton (e.g. from CGf2m::knownField() or a caller's own static
instance), never a per-instance owner. This is a deliberate, narrower exception to the
by-value-curve-ownership rule CEcdsa's key classes follow (see ecdsa.cpp): that rule
exists because a CEcCurve can be a per-*instance* member whose owner (a CEcdsa object)
may be destroyed before a key derived from it, whereas an SGf2mField is only ever a
program-lifetime constant, so there is no equivalent dangling-pointer risk here.

## Constants

- `static constexpr size_t LIMB_COUNT = 9` --- Fixed limb capacity: 9 * 64 = 576 bits, enough for m up to 571 (this library's largest known field).
- `static const SGf2mField* knownFieldPtr(EGf2mKnownField field)` --- Retrieves a known field by its enum identifier, as a stable pointer to the program-lifetime singleton itself rather than a copy -- suitable for storing in a CGf2m's own non-owning field pointer (see this class's own doc comment on that design), unlike knownField() above, which copies the value out.

## Methods

### `CGf2m() = default`

Default constructor; a zero-valued element with no associated field. Only meaningful
once assigned from a properly constructed instance.

### `CGf2m(const SGf2mField& field, uint64_t value)`

- **`field`** --- The field this element belongs to.
- **`value`** --- The value to initialize this element with (interpreted as a small integer, i.e. its bits directly become this element's polynomial coefficients).

### `static bool knownField(EGf2mKnownField field, SGf2mField& out)`

Retrieves a known field by its enum identifier.

- **`field`** --- The known field identifier.
- **`out`** --- Receives the corresponding SGf2mField instance.

**Returns:** true if field was a valid, known identifier; false otherwise (out is left unchanged).

### `static bool fromBigEndian(const SGf2mField& field, SReadOnlyByteSpan bytes, CGf2m& out)`

Parses a big-endian byte sequence into a field element.

- **`field`** --- The field to parse the value into.
- **`bytes`** --- The big-endian bytes to parse.
- **`out`** --- Receives the parsed value.

**Returns:** true if bytes encoded a value strictly less than 2^field.m; false otherwise (out is left unchanged).

### `static bool fromHex(const SGf2mField& field, const char* hex, CGf2m& out)`

Parses a hex string (optionally "0x"/"0X"-prefixed) into a field element.

- **`field`** --- The field to parse the value into.
- **`hex`** --- The hex string to parse.
- **`out`** --- Receives the parsed value.

**Returns:** true if hex was well-formed and encoded a value strictly less than 2^field.m; false otherwise (out is left unchanged).

### `void toBigEndian(TArray<uint8_t>& out) const`

Serializes this value to a fixed-width, zero-padded big-endian byte sequence,
ceil(field.m / 8) bytes wide.

- **`out`** --- The destination array, replacing any content it previously held.

### `CBigNum toInteger() const`

Converts this element to an integer, per FIPS 186-4 Appendix C.2: this element's m-bit
polynomial-basis representation, reinterpreted directly as an unsigned integer.

**Returns:** The equivalent CBigNum value.

### `inline const SGf2mField* field() const`

**Returns:** The field this element belongs to (null if default-constructed).

### `size_t fieldByteLen() const`

**Returns:** The width, in bytes, of one field element (ceil(field()->m / 8)).

### `bool isZero() const`

**Returns:** true if this value is zero.

### `bool testBit(size_t index) const`

Tests a single bit (polynomial coefficient).

- **`index`** --- The zero-based bit position (0 = the constant term).

**Returns:** true if the bit is set; false if it's clear or beyond LIMB_COUNT * 64.

### `void setBit(size_t index)`

Sets a single bit (polynomial coefficient).

- **`index`** --- The zero-based bit position (0 = the constant term); ignored if beyond LIMB_COUNT * 64.

### `bool equals(const CGf2m& other) const`

- **`other`** --- The other value to compare with.

**Returns:** true if both values are equal.

### `inline bool operator==(const CGf2m& other) const`

### `inline bool operator!=(const CGf2m& other) const`

### `CGf2m& add(const CGf2m& other)`

- **`other`** --- The value to add.

**Returns:** *this, mutated to this + other (bitwise XOR).

### `CGf2m& mul(const CGf2m& other)`

- **`other`** --- The value to multiply by.

**Returns:** *this, mutated to (this * other) mod field()'s reduction polynomial.

### `CGf2m& square()`

**Returns:** *this, mutated to this^2 mod field()'s reduction polynomial.

### `CGf2m& inverse()`

Computes the multiplicative inverse via the binary extended Euclidean algorithm.

**Returns:** *this, mutated to this^-1 mod field()'s reduction polynomial. Undefined if this is zero.

## Example

Arithmetic in GF(2^m), the binary field the NIST B-/K- curves live in. A CGf2m keeps a non-owning pointer to its SGf2mField, so build one from knownFieldPtr()'s program-lifetime singleton: a field copied onto the stack leaves every element derived from it dangling.

```cpp
const SGf2mField* field = CGf2m::knownFieldPtr(EGF2M_M163);
if (!field) {
    return;
}

CGf2m b;
if (!CGf2m::fromHex(*field, "0x07b6882caaefa84f9554ff8428bd88e246d2782ae2", b)) {
    return;   // malformed, or not strictly below 2^163
}

CGf2m product(*field, 2);
product.mul(b);          // mutates product, as every operation here does

if (product.isZero()) {
    return;              // inverse() is undefined for zero
}

CGf2m check = product;   // copy first: inverse() would otherwise consume product
check.inverse();

TArray<uint8_t> wire;
product.toBigEndian(wire);   // always fieldByteLen() bytes -- 21 for GF(2^163)
```

---

*Reference generated from [`certpp/utils/gf2m.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/utils/gf2m.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

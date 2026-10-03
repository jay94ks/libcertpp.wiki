# CBigNum

`#include <certpp/utils/bignum.hpp>` --- `certpp`

An arbitrary-precision, non-negative integer, stored as a little-endian array of 32-bit
limbs. Backs the modular arithmetic (RSA/DSA key generation and sign/verify, elliptic-curve
field/scalar arithmetic) every crypto/asyms/ implementation needs -- not tied to any one
algorithm (or even to crypto/ specifically), so it lives under utils/ rather than crypto/.

## Methods

### `CBigNum()`

Default constructor; the value zero.

### `CBigNum(uint64_t value)`

- **`value`** --- The value to initialize this CBigNum with.

### `CBigNum(const CBigNum& other) = default`

### `CBigNum(CBigNum&& other) noexcept = default`

### `CBigNum& operator=(const CBigNum& other) = default`

### `CBigNum& operator=(CBigNum&& other) noexcept = default`

### `~CBigNum() = default`

### `void secureClear()`

Overwrites this value's limbs with zeroes (via CSecure::zero, so the compiler may not
drop it) and resets the value to zero, for a secret that should not be left in the
heap block after it is freed.

This is opt-in rather than something the destructor does, and that was settled by
measurement rather than taste: making ~CBigNum() clear unconditionally cost 22% across
the asymmetric test suites and 32% on X25519 alone, because a scalar multiplication
creates a great many short-lived temporaries and the overwhelming majority of them
hold public intermediates.

Which leaves a real limitation worth stating plainly: this reaches only the values a
caller names and clears. A temporary produced inside an expression, or inside
modExp()/modInverse(), is freed without being cleared, so this reduces the window a
secret stays in freed memory rather than eliminating it. The values worth naming are
the ones whose exposure is catastrophic -- an ECDSA/DSA nonce or an EdDSA nonce,
either of which yields the private key outright given a signature over it.

### `static CBigNum fromBigEndian(SReadOnlyByteSpan bytes)`

Parses a big-endian byte sequence (an unsigned magnitude) into a CBigNum.

- **`bytes`** --- The big-endian bytes to parse.

**Returns:** The parsed value.

### `static CBigNum fromLittleEndian(SReadOnlyByteSpan bytes)`

Parses a little-endian byte sequence (an unsigned magnitude) into a CBigNum -- the
wire format RFC 7748/RFC 8032 use, as opposed to this class's own big-endian
convention.

- **`bytes`** --- The little-endian bytes to parse.

**Returns:** The parsed value.

### `static CBigNum fromBigEndianTruncated(SReadOnlyByteSpan bytes, size_t bitsN)`

Parses the leftmost bitsN bits of a big-endian byte sequence into a CBigNum (or all of
it, if it's shorter than bitsN bits) -- FIPS 186-4 4.6/6.4's digest-truncation rule for
DSA/ECDSA signing and verification ("z").

- **`bytes`** --- The big-endian bytes to parse (typically a message digest).
- **`bitsN`** --- The number of leading bits to keep.

**Returns:** The parsed, possibly-truncated value.

### `static bool fromHex(const char* hex, CBigNum& out)`

Parses a hex string (optionally "0x"/"0X"-prefixed) into a CBigNum.

- **`hex`** --- The hex string to parse.
- **`out`** --- Receives the parsed value.

**Returns:** true if hex was well-formed; false otherwise (out is left unchanged).

### `void toBigEndian(TArray<uint8_t>& out) const`

Serializes this value to a minimal-length big-endian byte sequence. Zero serializes
as a single 0x00 byte.

- **`out`** --- The destination array, replacing any content it previously held.

### `bool toBigEndian(const SByteSpan& out) const`

Serializes this value to a fixed-width, zero-padded big-endian byte sequence.

- **`out`** --- The destination span; its size fixes the output width.

**Returns:** true if this value fits in out.size bytes; false otherwise (out is left unchanged).

### `bool toLittleEndian(const SByteSpan& out) const`

Serializes this value to a fixed-width, zero-padded little-endian byte sequence -- the
wire format RFC 7748/RFC 8032 use, as opposed to this class's own big-endian
convention.

- **`out`** --- The destination span; its size fixes the output width.

**Returns:** true if this value fits in out.size bytes; false otherwise (out is left unchanged).

### `bool isZero() const`

**Returns:** true if this value is zero.

### `bool isEven() const`

**Returns:** true if this value is even.

### `bool testBit(size_t index) const`

Tests a single bit.

- **`index`** --- The zero-based bit position (0 = least significant).

**Returns:** true if the bit is set; false if it's clear or beyond bitLength().

### `void setBit(size_t index)`

Sets a single bit, growing this value's storage if needed.

- **`index`** --- The zero-based bit position (0 = least significant) to set.

### `size_t bitLength() const`

**Returns:** The number of significant bits (0 for a zero value).

### `int32_t compare(const CBigNum& other) const`

Compares this value with another.

- **`other`** --- The other value to compare with.

**Returns:** A negative value if this is less than other, zero if equal, positive if greater.

### `inline bool operator==(const CBigNum& other) const`

### `inline bool operator!=(const CBigNum& other) const`

### `inline bool operator<(const CBigNum& other) const`

### `inline bool operator<=(const CBigNum& other) const`

### `inline bool operator>(const CBigNum& other) const`

### `inline bool operator>=(const CBigNum& other) const`

### `CBigNum& add(const CBigNum& other)`

- **`other`** --- The value to add.

**Returns:** *this, mutated to this + other.

### `CBigNum& sub(const CBigNum& other)`

- **`other`** --- The value to subtract; must not exceed this value.

**Returns:** *this, mutated to this - other.

### `CBigNum& mul(const CBigNum& other)`

- **`other`** --- The value to multiply by.

**Returns:** *this, mutated to this * other.

### `void divMod(const CBigNum& divisor, CBigNum& outQuotient, CBigNum& outRemainder) const`

Divides this value by divisor, computing both the quotient and remainder. Unlike the
mutating operations above, this leaves this value unchanged -- it already reports its
results via the two out parameters instead of returning a changed copy of this value.

- **`divisor`** --- The divisor; must not be zero.
- **`outQuotient`** --- Receives this / divisor.
- **`outRemainder`** --- Receives this % divisor.

### `CBigNum& mod(const CBigNum& modulus)`

- **`modulus`** --- The modulus; must not be zero.

**Returns:** *this, mutated to this % modulus.

### `CBigNum& mulMod(const CBigNum& other, const CBigNum& modulus)`

- **`other`** --- The value to multiply by.
- **`modulus`** --- The modulus; must not be zero.

**Returns:** *this, mutated to (this * other) % modulus.

### `CBigNum& modSub(const CBigNum& other, const CBigNum& modulus)`

- **`other`** --- The value to subtract.
- **`modulus`** --- The modulus; must not be zero.

**Returns:** *this, mutated to (this - other) mod modulus, without sub()'s this >= other precondition.

### `CBigNum& modNeg(const CBigNum& modulus)`

- **`modulus`** --- The modulus; must not be zero.

**Returns:** *this, mutated to -this mod modulus (0 if this is a multiple of modulus).

### `CBigNum& shl(size_t bits)`

- **`bits`** --- The number of bits to shift by.

**Returns:** *this, mutated to this shifted left by bits (this * 2^bits).

### `CBigNum& shr(size_t bits)`

- **`bits`** --- The number of bits to shift by.

**Returns:** *this, mutated to this shifted right by bits (this / 2^bits, truncated).

### `static CBigNum gcd(CBigNum a, CBigNum b)`

- **`a`** --- One value.
- **`b`** --- The other value.

**Returns:** The greatest common divisor of a and b.

### `static bool modInverse(const CBigNum& value, const CBigNum& modulus, CBigNum& out)`

Computes the modular multiplicative inverse.

- **`value`** --- The value to invert.
- **`modulus`** --- The modulus; must not be zero.
- **`out`** --- Receives value^-1 mod modulus.

**Returns:** true if value and modulus are coprime (an inverse exists); false otherwise.

### `static CBigNum modExp(const CBigNum& base, const CBigNum& exponent, const CBigNum& modulus)`

Computes modular exponentiation via square-and-multiply.

- **`base`** --- The base.
- **`exponent`** --- The exponent.
- **`modulus`** --- The modulus; must not be zero.

**Returns:** (base ^ exponent) % modulus.

### `static void condSwap(bool swap, CBigNum& a, CBigNum& b)`

Conditionally swaps a and b. NOT constant-time (a plain branch) -- this class's
schoolbook arithmetic already isn't constant-time, so this adds no new side channel;
correctness/simplicity over side-channel hardening, consistent with this library's
other early-stage priorities (see eccurve.hpp's own doc comment).

- **`swap`** --- Whether to swap a and b.
- **`a`** --- One value.
- **`b`** --- The other value.

### `static bool random(size_t bits, CBigNum& out)`

Generates a uniformly random value in [0, 2^bits), via crypto::CRng.

- **`bits`** --- The number of bits of randomness to draw.
- **`out`** --- Receives the random value.

**Returns:** true on success; false if the underlying CRng::fill() call failed.

### `static bool randomBelow(const CBigNum& bound, CBigNum& out)`

Generates a uniformly random value in [0, bound), via crypto::CRng.

- **`bound`** --- The exclusive upper bound; must not be zero.
- **`out`** --- Receives the random value.

**Returns:** true on success; false if bound is zero or the underlying CRng::fill() call failed.

### `bool isProbablePrime(size_t rounds = 20) const`

Tests whether this value is probably prime, via Miller-Rabin (preceded by trial
division against the small primes below 1000).

- **`rounds`** --- The number of Miller-Rabin rounds to run.

**Returns:** true if this value is probably prime (false-positive probability at most 4^-rounds); false if it's definitely composite.

### `static bool generatePrime(size_t bits, CBigNum& out)`

Generates a random probable prime of exactly bits bits. The top two bits and the
bottom bit are always set, so a product of two such primes always has exactly 2*bits
bits and is always odd.

- **`bits`** --- The bit length to generate; must be at least 2.
- **`out`** --- Receives the generated prime.

**Returns:** true on success; false on failure (invalid bits, or a CRng::fill() failure).

## Example

Modular arithmetic on an arbitrary-precision unsigned integer. add/sub/mul/mod/mulMod mutate the value they are called on and return it only so calls can be chained, so a caller that still needs the original has to copy it first -- the most common way to corrupt a computation with this class.

```cpp
// given: const CBigNum& base, const CBigNum& modulus
CBigNum product = base;             // copy: base itself has to survive this
product.mulMod(CBigNum(3), modulus);

CBigNum inverse;
if (!CBigNum::modInverse(product, modulus, inverse)) {
    return;   // product and modulus are not coprime, so no inverse exists
}

uint8_t wire[32];
SByteSpan field(wire, sizeof(wire));
if (!inverse.toBigEndian(field)) {
    return;   // wider than 32 bytes: nothing was written, rather than a truncated value
}

// Both copies of a secret scalar have to go: the span, and the heap limbs behind the value.
CSecure::zero(field);
inverse.secureClear();
```

---

*Reference generated from [`certpp/utils/bignum.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/utils/bignum.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# CMontgomery

`#include <certpp/utils/montgomery.hpp>` --- `certpp`

A fixed, odd modulus together with the constants that let modular arithmetic against it
run without any big-number division: Montgomery's n' = -m^-1 mod 2^32 and R^2 mod m,
where R = 2^(32*limbs(m)).

CBigNum::mulMod() has nowhere to cache anything, so it is necessarily mul() followed by
mod(), and mod() is a full Knuth-D long division -- which every single modular multiply in
a scalar multiplication then pays for. This class exists to hoist that cost out of the
loop: build one instance per modulus, then every mul()/add()/sub() against it costs
multiplications and limb-wise carries instead. It does not replace CBigNum::mulMod() or
CBigNum::mod(): Montgomery reduction requires an odd modulus, and those two must keep
working for any non-zero modulus (including an even one), so they are left exactly as they
were and this is an additional, opt-in fast path alongside them.

Two domains are in play, and mixing them up is the one way to misuse this class:

- *Ordinary* form is the plain residue a, in [0, m).
- *Montgomery* form is a*R mod m. toMont()/fromMont() convert between the two, one()
  is the Montgomery form of 1, and mul() multiplies two Montgomery-form values into a
  third (mul(A, B) where A = a*R and B = b*R yields a*b*R, still Montgomery form).

add(), sub(), dbl() and neg() are the same operation in either domain (the mapping
a -> a*R is linear), so a caller that works wholly in Montgomery form converts its inputs
in, runs the whole computation, and converts only its results back out. mulMod() is
provided for a caller that does not want to think about domains at all: it takes and
returns ordinary form, matching CBigNum::mulMod()'s semantics exactly, at the cost of one
extra reduction per call.

Every operation mutates its first argument in place and returns a reference to it, matching
CBigNum's own convention -- a caller that still needs an operand's previous value must copy
it first. The modulus itself is immutable, so an instance is safe to share across threads.

## Methods

### `CMontgomery()`

Default constructor; an invalid, unusable context (isValid() returns false). Only
meaningful once copy-assigned from a properly constructed instance.

### `explicit CMontgomery(const CBigNum& modulus)`

- **`modulus`** --- The modulus to precompute against; must be non-zero and odd, or the resulting instance is invalid (see isValid()).

### `CMontgomery(const CMontgomery& other) = default`

### `CMontgomery(CMontgomery&& other) noexcept = default`

### `CMontgomery& operator=(const CMontgomery& other) = default`

### `CMontgomery& operator=(CMontgomery&& other) noexcept = default`

### `~CMontgomery() = default`

### `bool isValid() const`

**Returns:** true if this context was built from a non-zero, odd modulus and every operation below will behave; false otherwise, in which case every operation below is a no-op (leaving its operand untouched, returning its argument unchanged, or returning zero from modExp()) and the caller should be using CBigNum::mod()/mulMod() instead.

### `const CBigNum& modulus() const`

**Returns:** The modulus this context was built from (zero for an invalid context).

### `const CBigNum& one() const`

**Returns:** The Montgomery form of 1 (R mod m) -- the multiplicative identity in the Montgomery domain, which is what a Jacobian/projective "Z = 1" has to be initialized to when the whole computation runs in that domain.

### `CBigNum toMont(const CBigNum& value) const`

Converts an ordinary residue into Montgomery form (value*R mod m). Accepts a value of
any magnitude, reducing it first if it is not already below the modulus.

- **`value`** --- The ordinary-form value to convert.

**Returns:** value*R mod m.

### `CBigNum fromMont(const CBigNum& value) const`

Converts a Montgomery-form value back to an ordinary residue.

- **`value`** --- The Montgomery-form value to convert.

**Returns:** value*R^-1 mod m.

### `CBigNum& mul(CBigNum& acc, const CBigNum& other) const`

Multiplies two Montgomery-form values, yielding a Montgomery-form product. Passing the
same object as both arguments (squaring) is explicitly supported.

- **`acc`** --- The first operand, in Montgomery form; receives the product.
- **`other`** --- The second operand, in Montgomery form.

**Returns:** acc, mutated to acc*other*R^-1 mod m.

### `CBigNum& mulMod(CBigNum& acc, const CBigNum& other) const`

Multiplies two *ordinary*-form values modulo the modulus -- the division-free
equivalent of acc.mulMod(other, modulus()), for a caller that does not otherwise work
in the Montgomery domain. Costs one more reduction pass than mul().

- **`acc`** --- The first operand, in ordinary form; receives the product.
- **`other`** --- The second operand, in ordinary form.

**Returns:** acc, mutated to (acc*other) mod m.

### `CBigNum& add(CBigNum& acc, const CBigNum& other) const`

Adds modulo the modulus. Valid in either domain, since a -> a*R is linear.

- **`acc`** --- The first operand; receives the sum.
- **`other`** --- The second operand.

**Returns:** acc, mutated to (acc + other) mod m.

### `CBigNum& sub(CBigNum& acc, const CBigNum& other) const`

Subtracts modulo the modulus, without CBigNum::sub()'s acc >= other precondition.
Valid in either domain, since a -> a*R is linear.

- **`acc`** --- The value to subtract from; receives the difference.
- **`other`** --- The value to subtract.

**Returns:** acc, mutated to (acc - other) mod m.

### `CBigNum& dbl(CBigNum& acc) const`

Doubles modulo the modulus. Valid in either domain, since a -> a*R is linear.

- **`acc`** --- The value to double.

**Returns:** acc, mutated to (acc + acc) mod m.

### `CBigNum& neg(CBigNum& acc) const`

Negates modulo the modulus. Valid in either domain, since a -> a*R is linear.

- **`acc`** --- The value to negate.

**Returns:** acc, mutated to (-acc) mod m (zero if acc is a multiple of m).

### `CBigNum modExp(const CBigNum& base, const CBigNum& exponent) const`

Modular exponentiation via square-and-multiply in the Montgomery domain -- the
division-free equivalent of CBigNum::modExp(base, exponent, modulus()), which pays for
a long division per squaring.

- **`base`** --- The base, in ordinary form.
- **`exponent`** --- The exponent.

**Returns:** (base ^ exponent) mod m, in ordinary form (1 for a zero exponent, including 0^0, matching CBigNum::modExp()).

## Example

A division-free modular-arithmetic context precomputed for one fixed modulus. It needs an odd modulus: built from an even or zero one, isValid() is false and every operation silently does nothing, so that check is not optional. CBigNum::mod()/mulMod() stay the path for any modulus.

```cpp
// given: const CBigNum& modulus, const CBigNum& base, const CBigNum& exponent
CMontgomery mont(modulus);
if (!mont.isValid()) {
    return;   // zero or even; use CBigNum::modExp() instead of getting no-ops
}

const CBigNum direct = mont.modExp(base, exponent);   // ordinary form in, ordinary form out

// Working in the Montgomery domain instead: convert in once, compute, convert back once.
// Mixing a converted value with an unconverted one is the way to misuse this class.
CBigNum acc = mont.toMont(base);
mont.mul(acc, acc);              // squaring through the same object is supported
mont.add(acc, mont.one());       // one() is R mod m, the Montgomery form of 1
const CBigNum ordinary = mont.fromMont(acc);

if (direct.compare(mont.modulus()) >= 0 || ordinary.compare(mont.modulus()) >= 0) {
    return;   // never happens: every result comes back already reduced
}
```

---

*Reference generated from [`certpp/utils/montgomery.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/utils/montgomery.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# SMlKemPoly

`#include <certpp/crypto/kems/mlkem.hpp>` --- `certpp::crypto`

One element of ML-KEM's polynomial ring R_q = Z_q[X]/(X^256 + 1), q = 3329 (FIPS 203 2.4.4),
held as 256 coefficients each reduced into [0, MODULUS).

The same layout also carries NTT-domain values, which are 128 degree-1 blocks rather than a
polynomial. FIPS 203 itself does not distinguish the two representations in its data types
either, so which one an instance holds is the caller's to track.

Two properties of this ring drive everything built on it. It is *negacyclic*: X^256 == -1,
so a product overflowing degree 255 wraps round negated rather than simply wrapping. And q
was chosen so that 17 has order exactly 256, which is what makes a Number-Theoretic
Transform possible and multiplication cheap.

## Constants

- `static constexpr size_t COEFFICIENTS = 256` --- Coefficients per polynomial.
- `static constexpr int32_t MODULUS = 3329` --- The prime modulus, q.
- `static constexpr int32_t ROOT_OF_UNITY = 17` --- A primitive 256th root of unity mod MODULUS, from which the NTT twiddles derive.

## Fields

- `int16_t coeffs[COEFFICIENTS]`

## Example

Samples one noise polynomial and measures how small its coefficients are. They come back reduced into [0, MODULUS), so a CBD sample of -1 reads as 3328 rather than as a negative int16_t -- centre them before measuring or comparing anything.

```cpp
// given: const SReadOnlyByteSpan& prfOutput
SMlKemPoly noise;
if (!CMlKemSampler::samplePolyCbd(2, prfOutput, noise)) {
    return;         // eta out of range, or prfOutput was not 64*eta = 128 bytes
}

int32_t norm = 0;
for (size_t i = 0; i < SMlKemPoly::COEFFICIENTS; ++i) {
    int32_t coeff = noise.coeffs[i];
    if (coeff > SMlKemPoly::MODULUS / 2) {
        coeff -= SMlKemPoly::MODULUS;       // the representative in (-q/2, q/2]
    }

    coeff = coeff < 0 ? -coeff : coeff;
    norm = coeff > norm ? coeff : norm;
}

// norm is at most eta, which is what makes these the "small" error terms Module-LWE
// needs. The same 256-coefficient layout also carries NTT-domain values -- 128 degree-1
// blocks -- and nothing in the struct says which one an instance holds.
if (norm > 2) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/kems/mlkem.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/kems/mlkem.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

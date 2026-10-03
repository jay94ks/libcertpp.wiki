# CMlKemSampler

`#include <certpp/crypto/kems/mlkem.hpp>` --- `certpp::crypto`

ML-KEM's two samplers: `SampleNTT` (FIPS 203 Algorithm 7), which rejection-samples a uniform
NTT-domain polynomial from a SHAKE128 stream, and `SamplePolyCBD` (Algorithm 8), which turns
PRF output into the small-coefficient "noise" the Module-LWE assumption needs.

`sampleNtt()` is why `SHAKE128::squeeze()` exists. It consumes the XOF three bytes at a time
and keeps going until 256 coefficients have been *accepted*, so the amount of stream it needs
is not known in advance -- between 453 and 498 bytes in practice, about three SHAKE128 rate
blocks, varying with the seed. A fixed-length `finish()` cannot express that.

Both are deterministic functions of their inputs, and the byte order in which the seed, the
indices and the stream are consumed is part of ML-KEM's wire format rather than an
implementation detail.

## Methods

### `static bool sampleNtt( const SReadOnlyByteSpan& seed, uint8_t firstIndex, uint8_t secondIndex, SMlKemPoly& out )`

Rejection-samples a uniform polynomial in the NTT domain from SHAKE128(seed || first ||
second) (FIPS 203 Algorithm 7).

Note the index order. FIPS 203's matrix expansion calls this as
`SampleNTT(rho || j || i)` -- the indices transposed relative to the natural loop order,
which the standard's own margin note calls out. This function appends exactly what it is
given, in order, so passing them the right way round is the caller's responsibility.

- **`seed`** --- A 32-byte seed (FIPS 203's rho).
- **`firstIndex`** --- The byte appended at offset 32.
- **`secondIndex`** --- The byte appended at offset 33.
- **`out`** --- Receives 256 coefficients, each in [0, SMlKemPoly::MODULUS).

**Returns:** true on success; false if seed is not 32 bytes or the XOF failed.

### `static bool samplePolyCbd( size_t eta, const SReadOnlyByteSpan& prfOutput, SMlKemPoly& out )`

Samples a polynomial from the centered binomial distribution with parameter eta
(FIPS 203 Algorithm 8): each coefficient is the difference of two sums of eta bits, so it
lands in [-eta, eta] before being reduced into [0, SMlKemPoly::MODULUS).

- **`eta`** --- The distribution parameter; ML-KEM uses 2 or 3.
- **`prfOutput`** --- Exactly 64*eta bytes of PRF output.
- **`out`** --- Receives 256 coefficients.

**Returns:** true on success; false if eta is out of range or prfOutput is the wrong size.

## Example

Expands one entry of ML-KEM's public matrix A. The index order is the whole point: FIPS 203 computes A[i][j] as SampleNTT(rho || j || i), transposed relative to the natural loop order, and this function appends exactly the two bytes it is handed, in the order it is handed them.

```cpp
// given: const SReadOnlyByteSpan& rho, size_t i, size_t j
// rho is the 32-byte seed out of G(d || k), and j goes in ahead of i.
SMlKemPoly aHat;
if (!CMlKemSampler::sampleNtt(rho, static_cast<uint8_t>(j), static_cast<uint8_t>(i), aHat)) {
    return;         // rho was not 32 bytes, or the SHAKE128 XOF failed
}

// How much of the XOF stream that consumed is not knowable in advance -- it rejection-
// samples until 256 coefficients are accepted -- which is why SHAKE128::squeeze() exists.
// What comes back is an NTT-domain value, 128 degree-1 blocks rather than a polynomial,
// even though the type is the same SMlKemPoly a polynomial uses; nothing in it records
// which, so tracking that is the caller's job, as it is in FIPS 203 itself.
```

---

*Reference generated from [`certpp/crypto/kems/mlkem.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/kems/mlkem.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# SMlKemParams

`#include <certpp/crypto/kems/mlkem.hpp>` --- `certpp::crypto`

One of ML-KEM's three parameter sets (FIPS 203 Table 2), with the sizes it implies.

Only the five tabulated parameters are stored; every size is derived from them. That is
deliberate -- a mistyped key or ciphertext length is exactly the sort of error that stays
internally consistent and is caught only by an external test vector, so the sizes are made
impossible to write down incorrectly. The derived figures are asserted against FIPS 203's
own published table in the test suite.

Note that `k` doubles as the domain-separation byte appended to the seed in K-PKE key
generation's `G(d || k)`. That byte was added after FIPS 203's initial public draft, so
round-3 Kyber code omits it -- and omitting it yields a scheme that works perfectly with
itself and interoperates with nothing.

## Constants

- `static constexpr SMlKemParams mlKem512()` --- ML-KEM-512 (k=2, eta1=3, eta2=2, du=10, dv=4).
- `static constexpr SMlKemParams mlKem768()` --- ML-KEM-768 (k=3, eta1=2, eta2=2, du=10, dv=4).
- `static constexpr SMlKemParams mlKem1024()` --- ML-KEM-1024 (k=4, eta1=2, eta2=2, du=11, dv=5).
- `static constexpr size_t MAX_K = 4` --- The largest module rank any parameter set uses, for sizing fixed-capacity buffers.
- `static constexpr size_t maxCiphertextBytes()` --- The largest ciphertext any parameter set produces, for sizing fixed-capacity buffers.  Derived from ML-KEM-1024 rather than written out, for the same reason the sizes above are: du and dv both grow with k, so the largest set is also the largest ciphertext.

## Fields

- `size_t k`
- `size_t eta1` --- < Module rank: 2, 3 or 4; also the G() domain-separation byte.
- `size_t eta2` --- < CBD parameter for the secret and the encryption randomness.
- `size_t du` --- < CBD parameter for the error terms.
- `size_t dv` --- < Compression width for the ciphertext's u component.

## Methods

### `constexpr size_t ekBytes() const`

Encapsulation key size: 384*k for the encoded t-hat, plus the 32-byte seed rho.

**Returns:** The size in bytes (800, 1184 or 1568).

### `constexpr size_t dkBytes() const`

Decapsulation key size: dk_PKE || ek || H(ek) || z.

**Returns:** The size in bytes (1632, 2400 or 3168).

### `constexpr size_t dkPkeBytes() const`

The K-PKE decapsulation key size, which is the leading portion of dkBytes().

**Returns:** The size in bytes.

### `constexpr size_t ciphertextBytes() const`

Ciphertext size: 32*du*k for the compressed u, plus 32*dv for the compressed v.

**Returns:** The size in bytes (768, 1088 or 1568).

### `constexpr size_t sharedSecretBytes() const`

Shared secret size, 32 bytes for every parameter set.

**Returns:** The size in bytes.

### `constexpr size_t seedBytes() const`

Seed and message size, 32 bytes for every parameter set.

**Returns:** The size in bytes.

### `constexpr bool equals(const SMlKemParams& other) const`

Field-by-field equality.

- **`other`** --- The parameter set to compare against.

**Returns:** true if every parameter matches.

### `constexpr bool isValid() const`

Reports whether this is one of FIPS 203's three parameter sets.

Every CMlKem entry point rejects anything else outright rather than trying to
accommodate it, and that is a safety requirement rather than pedantry: the
implementation sizes its fixed-capacity buffers from MAX_K and maxCiphertextBytes(), so
a hand-built set with a larger k or wider du/dv would overflow them. The standard
defines no fourth set, so refusing is both the safe answer and the correct one.

**Returns:** true if this equals mlKem512(), mlKem768() or mlKem1024().

## Example

Encapsulates under whichever parameter set an EKems names, taking every length off the parameter set instead of writing it down -- a mistyped key or ciphertext length stays internally consistent and is caught only by an external test vector. isValid() guards a set that came from anywhere but these accessors, since a larger k would overflow the fixed-capacity buffers inside. The message must be fresh CSPRNG output.

```cpp
// given: EKems which, const SReadOnlyByteSpan& ek, const SReadOnlyByteSpan& message
SMlKemParams params{};
if (!MLKEM::paramsOf(which, params) || !params.isValid()) {
    return;         // which named no ML-KEM parameter set
}

// ekBytes() is 384*k + 32: 800, 1184 or 1568. checkEncapsulationKey() applies the same
// figure, and also rejects an encoding whose t-hat segments are not all below q.
if (!CMlKem::checkEncapsulationKey(params, ek)) {
    return;
}

// Two buffers wide enough for any set, each narrowed to the width this one needs --
// CMlKem refuses a span of any other length rather than writing a prefix of it.
uint8_t ctBuf[SMlKemParams::maxCiphertextBytes()], ssBuf[32];
SByteSpan ciphertext(ctBuf, params.ciphertextBytes());
SByteSpan sharedSecret(ssBuf, params.sharedSecretBytes());
if (!CMlKem::encapsulate(params, ek, message, ciphertext, sharedSecret)) {
    return;
}

CSecure::zero(sharedSecret);
```

---

*Reference generated from [`certpp/crypto/kems/mlkem.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/kems/mlkem.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

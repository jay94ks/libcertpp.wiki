# EAsymmetrics

`#include <certpp/crypto/keys.hpp>` --- `certpp::crypto`

The asymmetric algorithms this library implements (see crypto/asyms/ for each concrete
IAsymmetric): RSA, DSA, Ed25519/Ed448 (EdDSA), X25519 (Diffie-Hellman key agreement),
GOST R 34.10-2012 over each of its parameter sets, ML-DSA (FIPS 204, post-quantum) in
each of its three parameter sets, and every prime-field/binary-field
elliptic curve CEcdsa/CEcdsa2 supports. Lives here (rather than asym.hpp, where it's
used far more -- IAsymmetric::builtIn(), etc.) because
IKeyBase::algorithm() needs it too, and asym.hpp already includes this header (not the
other way around).

**Append, never insert.** This enum crosses an ABI boundary: libcertpp ships as a shared
object and is consumed as an installed package, so a caller compiled against an older
copy of this header keeps the numeric value it saw. Inserting a member in the middle
renumbers everything after it, and that caller then silently selects a different
algorithm -- it does not fail to link, and nothing diagnoses it. New members go
immediately before EASYM_MAX, which is itself only ever a bound and never stored.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `EASYM_RSA` | `0` | RSA algorithm |
| `EASYM_DSA` |  | DSA algorithm |
| `EASYM_ED25519` |  | Ed25519 algorithm |
| `EASYM_ED448` |  | Ed448 algorithm |
| `EASYM_P192` |  | P-192 algorithm |
| `EASYM_P224` |  | P-224 algorithm |
| `EASYM_P256` |  | P-256 algorithm |
| `EASYM_P384` |  | P-384 algorithm |
| `EASYM_P521` |  | P-521 algorithm |
| `EASYM_SECP256K1` |  | secp256k1 algorithm |
| `EASYM_BPOOL160R1` |  | Brainpool-160r1 algorithm |
| `EASYM_BPOOL192R1` |  | Brainpool-192r1 algorithm |
| `EASYM_BPOOL224R1` |  | Brainpool-224r1 algorithm |
| `EASYM_BPOOL256R1` |  | Brainpool-256r1 algorithm |
| `EASYM_BPOOL320R1` |  | Brainpool-320r1 algorithm |
| `EASYM_BPOOL384R1` |  | Brainpool-384r1 algorithm |
| `EASYM_BPOOL512R1` |  | Brainpool-512r1 algorithm |
| `EASYM_BPOOL160T1` |  | Brainpool-160t1 algorithm |
| `EASYM_BPOOL192T1` |  | Brainpool-192t1 algorithm |
| `EASYM_BPOOL224T1` |  | Brainpool-224t1 algorithm |
| `EASYM_BPOOL256T1` |  | Brainpool-256t1 algorithm |
| `EASYM_BPOOL320T1` |  | Brainpool-320t1 algorithm |
| `EASYM_BPOOL384T1` |  | Brainpool-384t1 algorithm |
| `EASYM_BPOOL512T1` |  | Brainpool-512t1 algorithm |
| `EASYM_X25519` |  | X25519 algorithm |
| `EASYM_B163` |  | B-163 algorithm |
| `EASYM_K163` |  | K-163 algorithm |
| `EASYM_B233` |  | B-233 algorithm |
| `EASYM_K233` |  | K-233 algorithm |
| `EASYM_B283` |  | B-283 algorithm |
| `EASYM_K283` |  | K-283 algorithm |
| `EASYM_B409` |  | B-409 algorithm |
| `EASYM_K409` |  | K-409 algorithm |
| `EASYM_B571` |  | B-571 algorithm |
| `EASYM_K571` |  | K-571 algorithm |
| `EASYM_GOST256TEST` |  | GOST R 34.10-2012 over id-GostR3410-2001-TestParamSet; testing only |
| `EASYM_GOST256A` |  | GOST R 34.10-2012 over id-tc26-gost-3410-2012-256-paramSetA |
| `EASYM_GOST256B` |  | GOST R 34.10-2012 over id-tc26-gost-3410-2012-256-paramSetB |
| `EASYM_GOST256C` |  | GOST R 34.10-2012 over id-tc26-gost-3410-2012-256-paramSetC |
| `EASYM_GOST256D` |  | GOST R 34.10-2012 over id-tc26-gost-3410-2012-256-paramSetD |
| `EASYM_GOST512TEST` |  | GOST R 34.10-2012 over id-tc26-gost-3410-2012-512-paramSetTest; testing only |
| `EASYM_GOST512A` |  | GOST R 34.10-2012 over id-tc26-gost-3410-12-512-paramSetA |
| `EASYM_GOST512B` |  | GOST R 34.10-2012 over id-tc26-gost-3410-12-512-paramSetB |
| `EASYM_GOST512C` |  | GOST R 34.10-2012 over id-tc26-gost-3410-2012-512-paramSetC |
| `EASYM_MLDSA44` |  | ML-DSA-44 (FIPS 204), NIST security category 2 |
| `EASYM_MLDSA65` |  | ML-DSA-65 (FIPS 204), NIST security category 3 |
| `EASYM_MLDSA87` |  | ML-DSA-87 (FIPS 204), NIST security category 5 |
| `EASYM_MAX` |  |  |
| `EASYM_UNKNOWN` | `0xffffu` | Unknown algorithm |

## Example

Selects the algorithm builtIn() hands back, and names the key size generateKeyPair() demands. That size is in bits and is checked exactly: Ed448 wants 456, not 448, because its keys are 57 bytes -- a wrong size is ERET_KEY_SIZE, never rounded to the nearest supported one.

```cpp
crypto::IAsymmetricPtr ed448 = crypto::IAsymmetric::builtIn(crypto::EASYM_ED448);
if (!ed448) {
    return;
}

crypto::SKeyPair pair;
if (ed448->generateKeyPair(456, pair) != ERET_OK) {
    return;
}

// The key remembers which algorithm made it, so a certificate builder can pick the matching
// SubjectPublicKeyInfo OID without being told separately.
if (pair.privateKey->algorithm() != crypto::EASYM_ED448) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/keys.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

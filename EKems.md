# EKems

`#include <certpp/crypto/keys.hpp>` --- `certpp::crypto`

The key-encapsulation-mechanism (KEM) algorithms this library implements (see crypto/kems/
for each concrete IKem). A KEM is neither a signature algorithm (no sign()/verify()) nor
Diffie-Hellman-style key agreement (no deriveSharedSecret() between two independently
generated key pairs) -- it's IKem::encapsulate()/decapsulate(), see kem.hpp -- so it gets
its own key family here rather than reusing EAsymmetrics/IAsymmetricKeyBase, the same way
ESymmetrics/ISymmetricKey above don't reuse them either.

The three members are ML-KEM's parameter sets (FIPS 203 Table 2), all served by the one
MLKEM class (crypto/kems/mlkem.hpp) -- the same arrangement CEcdsa has across its curves.
A parameter set is not a key size that can be scaled: 512/768/1024 are names, and the
SKeySize each accepts is that same number rather than a modulus width or a security
strength. See docs/pqc-review.md.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `EKEM_MLKEM512` | `0` | ML-KEM-512 (FIPS 203), NIST security category 1 |
| `EKEM_MLKEM768` |  | ML-KEM-768 (FIPS 203), NIST security category 3 |
| `EKEM_MLKEM1024` |  | ML-KEM-1024 (FIPS 203), NIST security category 5 |
| `EKEM_MAX` |  |  |
| `EKEM_UNKNOWN` | `0xffffu` | Unknown algorithm |

## Example

Selects the ML-KEM parameter set. The three values are *names*, not scalable sizes: the SKeySize generateKeyPair() wants is that same number, and an instance built for one set rejects the other two outright.

```cpp
// given: crypto::EKems which, crypto::SKeySize label
crypto::IKemPtr kem = crypto::IKem::builtIn(which);
if (!kem) {
    return; // EKEM_MAX and EKEM_UNKNOWN land here
}

crypto::SKemKeyPair pair;
if (kem->generateKeyPair(label, pair) != ERET_OK) {
    return; // ERET_KEY_SIZE unless label is this instance's own parameter-set label
}

if (pair.publicKey->algorithm() != which) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/keys.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

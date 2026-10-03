# EEc2KnownCurves

`#include <certpp/crypto/ec2curve.hpp>` --- `certpp::crypto`

The known binary curves CEc2Curve::knownCurves() can retrieve by identifier, in the same
order they're defined in CEc2Curve::_knownCurves. A "B" (random) and "K" (Koblitz) curve
of the same bit size share the same underlying GF(2^m) field (see CGf2m::knownField()) --
only their curve coefficients a/b and base point/order differ.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `ECURVE2_UNKNOWN` | `0` | Not a valid curve identifier. |
| `ECURVE2_B163` |  | NIST B-163 (sect163r2). |
| `ECURVE2_K163` |  | NIST K-163 (sect163k1). |
| `ECURVE2_B233` |  | NIST B-233 (sect233r1). |
| `ECURVE2_K233` |  | NIST K-233 (sect233k1). |
| `ECURVE2_B283` |  | NIST B-283 (sect283r1). |
| `ECURVE2_K283` |  | NIST K-283 (sect283k1). |
| `ECURVE2_B409` |  | NIST B-409 (sect409r1). |
| `ECURVE2_K409` |  | NIST K-409 (sect409k1). |
| `ECURVE2_B571` |  | NIST B-571 (sect571r1). |
| `ECURVE2_K571` |  | NIST K-571 (sect571k1). |
| `ECURVE2_MAX` |  | Sentinel value representing the maximum known curve ID. |

## Example

Picks which binary curve knownCurves() copies out. A "B" and a "K" curve of the same bit size share one GF(2^m) field singleton, so between ECURVE2_B163 and ECURVE2_K163 only a, b, g and n differ -- the field pointer is literally the same object.

```cpp
crypto::CEc2Curve random;
crypto::CEc2Curve koblitz;
if (!crypto::CEc2Curve::knownCurves(crypto::ECURVE2_B163, random) ||
    !crypto::CEc2Curve::knownCurves(crypto::ECURVE2_K163, koblitz)) {
    return;
}

if (random.field != koblitz.field) {
    return; // cannot happen: the field is a program-lifetime singleton shared by both
}

crypto::IAsymmetricPtr algo =
    crypto::IAsymmetric::builtIn(crypto::CEc2Curve::identify(crypto::ECURVE2_K163));
if (!algo) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/ec2curve.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/ec2curve.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# EEcKnownCurves

`#include <certpp/crypto/eccurve.hpp>` --- `certpp::crypto`

The known curves CEcCurve::knownCurves() can retrieve by identifier, in the same order
they're defined in CEcCurve::_knownCurves.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `ECURVE_UNKNOWN` | `0` | Not a valid curve identifier. |
| `ECURVE_P192` |  | NIST P-192 (secp192r1). |
| `ECURVE_P224` |  | NIST P-224 (secp224r1). |
| `ECURVE_P256` |  | NIST P-256 (secp256r1). |
| `ECURVE_P384` |  | NIST P-384 (secp384r1). |
| `ECURVE_P521` |  | NIST P-521 (secp521r1). |
| `ECURVE_SECP256K1` |  | secp256k1 (the Bitcoin/Ethereum curve; SEC 2). |
| `ECURVE_BPOOL160R1` |  | brainpoolP160r1 (RFC 5639). |
| `ECURVE_BPOOL192R1` |  | brainpoolP192r1 (RFC 5639). |
| `ECURVE_BPOOL224R1` |  | brainpoolP224r1 (RFC 5639). |
| `ECURVE_BPOOL256R1` |  | brainpoolP256r1 (RFC 5639). |
| `ECURVE_BPOOL320R1` |  | brainpoolP320r1 (RFC 5639). |
| `ECURVE_BPOOL384R1` |  | brainpoolP384r1 (RFC 5639). |
| `ECURVE_BPOOL512R1` |  | brainpoolP512r1 (RFC 5639). |
| `ECURVE_BPOOL160T1` |  | brainpoolP160t1 (RFC 5639, the "twisted" counterpart of brainpoolP160r1). |
| `ECURVE_BPOOL192T1` |  | brainpoolP192t1 (RFC 5639, the "twisted" counterpart of brainpoolP192r1). |
| `ECURVE_BPOOL224T1` |  | brainpoolP224t1 (RFC 5639, the "twisted" counterpart of brainpoolP224r1). |
| `ECURVE_BPOOL256T1` |  | brainpoolP256t1 (RFC 5639, the "twisted" counterpart of brainpoolP256r1). |
| `ECURVE_BPOOL320T1` |  | brainpoolP320t1 (RFC 5639, the "twisted" counterpart of brainpoolP320r1). |
| `ECURVE_BPOOL384T1` |  | brainpoolP384t1 (RFC 5639, the "twisted" counterpart of brainpoolP384r1). |
| `ECURVE_BPOOL512T1` |  | brainpoolP512t1 (RFC 5639, the "twisted" counterpart of brainpoolP512r1). |
| `ECURVE_GOST256TEST` |  | id-GostR3410-2001-TestParamSet (RFC 7091 section 7.1). Testing only. |
| `ECURVE_GOST256A` |  | id-tc26-gost-3410-2012-256-paramSetA (RFC 7836 appendix A.2). |
| `ECURVE_GOST256B` |  | id-tc26-gost-3410-2012-256-paramSetB, a.k.a. id-GostR3410-2001-CryptoPro-A-ParamSet. |
| `ECURVE_GOST256C` |  | id-tc26-gost-3410-2012-256-paramSetC, a.k.a. id-GostR3410-2001-CryptoPro-B-ParamSet. |
| `ECURVE_GOST256D` |  | id-tc26-gost-3410-2012-256-paramSetD, a.k.a. id-GostR3410-2001-CryptoPro-C-ParamSet. |
| `ECURVE_GOST512TEST` |  | id-tc26-gost-3410-2012-512-paramSetTest (RFC 9215 appendix E). Testing only. |
| `ECURVE_GOST512A` |  | id-tc26-gost-3410-12-512-paramSetA (RFC 7836 appendix A.1). |
| `ECURVE_GOST512B` |  | id-tc26-gost-3410-12-512-paramSetB (RFC 7836 appendix A.1). |
| `ECURVE_GOST512C` |  | id-tc26-gost-3410-2012-512-paramSetC (RFC 7836 appendix A.2). |
| `ECURVE_MAX` |  | Sentinel value representing the maximum known curve ID. |

## Example

Picks which prime curve's domain parameters knownCurves() copies out. Its numbering is its own and does not line up with EAsymmetrics -- use CEcCurve::identify() to cross between them rather than casting.

```cpp
// given: crypto::EEcKnownCurves which
crypto::CEcCurve curve;
if (!crypto::CEcCurve::knownCurves(which, curve)) {
    return; // ECURVE_UNKNOWN and ECURVE_MAX are both rejected, and curve is left untouched
}

crypto::IAsymmetricPtr algo = crypto::IAsymmetric::builtIn(crypto::CEcCurve::identify(which));
if (!algo) {
    return;
}

// curve.p is the field prime, for coordinates; curve.n is the subgroup order, for scalars.
// They are different numbers and are never interchangeable.
if (curve.p.isZero() || curve.n.isZero()) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/eccurve.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/eccurve.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

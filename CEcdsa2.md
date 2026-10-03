# CEcdsa2

`#include <certpp/crypto/asyms/ecdsa2.hpp>` --- `certpp::crypto` --- implements `IAsymmetric`

ECDSA (FIPS 186-4 / SEC 1) over one of this library's known binary curves (see
EEc2KnownCurves: B-163/K-163 .. B-571/K-571). The binary-curve counterpart of CEcdsa --
see that class's doc comment for the shared reasoning (a single class parametrized by
curve, rather than one class per curve) -- but built on CEc2Curve/CGf2m instead of
CEcCurve/CBigNum for the point arithmetic. The actual ECDSA math (r/s reduced mod the
subgroup order n) is identical either way, since n stays a CBigNum regardless of curve
family; only the signed point's x-coordinate needs converting from a GF(2^m) element to
an integer first (FIPS 186-4 Appendix C.2: a field element's m-bit polynomial-basis
representation, reinterpreted directly as an unsigned integer -- the same bytes
CGf2m::toBigEndian()/CBigNum::fromBigEndian() already agree on).

Sign/verify only -- ECDSA has no encryption operation, so createEncrypter()/
createDecrypter() always report ERET_NOTSUP. keySizes() accepts exactly one size: the
chosen curve's field degree m (163/233/283/409/571 bits).

Public keys serialize as a SEC1 uncompressed point (0x04 || X || Y). Private keys
serialize as this library's own DER layout, identical in shape to CEcdsa's:
`SEQUENCE { version INTEGER (0), d INTEGER, publicKey OCTET STRING }`. Signatures
serialize as the standard `Ecdsa-Sig-Value ::= SEQUENCE { r INTEGER, s INTEGER }`
(RFC 3279/SEC 1).

## Methods

### `explicit CEcdsa2(EEc2KnownCurves which)`

- **`which`** --- The known binary curve to run ECDSA over.

### `ERetCode generateKeyPair(SKeySize keySize, SKeyPair& out) override`

### `ERetCode checkPrivateKey(const IPrivateKeyPtr& key) const override`

### `IPublicKeyPtr createPublicKey(const SReadOnlyByteSpan& keyData) const override`

### `IPrivateKeyPtr createPrivateKey(const SReadOnlyByteSpan& keyData) const override`

### `IAsymmetricContextPtr createContext() const override`

## Example

Signs a SHA-256 digest over the binary curve B-233 and verifies it from the public half alone. Unlike Ed25519/ML-DSA this really is a digest, and the output span comes back narrowed to the DER signature's real length -- passing sizeof(buf) onward would hash trailing garbage.

```cpp
// given: const SReadOnlyByteSpan& sha256Digest
CEcdsa2 ecdsa(ECURVE2_B233);    // keySizes() accepts only the field degree, 233
SKeyPair pair;
if (ecdsa.generateKeyPair(SKeySize(233), pair) != ERET_OK) {
    return;
}

IAsymmetricContextPtr ctx = ecdsa.createContext();
ctx->keyPair(pair);

uint8_t buf[128];
SByteSpan signature(buf, sizeof(buf));
if (ctx->sign(sha256Digest, signature) != ERET_OK) {
    return;
}

// SEQUENCE { r, s } is shorter than the buffer, so carry signature.size forward.
IAsymmetricContextPtr verifier = ecdsa.createContext();
verifier->keyPair(pair.publicKey, nullptr);
if (verifier->verify(sha256Digest, SReadOnlyByteSpan(signature.data, signature.size))
    != ERET_OK) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/asyms/ecdsa2.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/asyms/ecdsa2.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

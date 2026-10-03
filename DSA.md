# DSA

`#include <certpp/crypto/asyms/dsa.hpp>` --- `certpp::crypto` --- implements `IAsymmetric`

DSA (FIPS 186-4). Sign/verify only -- DSA has no encryption operation, so
createEncrypter()/createDecrypter() always report ERET_NOTSUP. keySizes() accepts the
three FIPS 186-4 approved (L, N) modulus/subgroup-order pairs, selected by L alone
(1024/160, 2048/256, 3072/256); generateKeyPair() also generates fresh domain parameters
(p, q, g) rather than requiring them supplied separately, since this library has no
separate domain-parameter type to share them through.

Keys serialize as DER SEQUENCEs of the domain parameters plus the key material:
createPrivateKey()/serialize() use the traditional (OpenSSL-compatible) DSAPrivateKey
layout, `SEQUENCE { version INTEGER (0), p, q, g, y, x }`; the public key layout,
`SEQUENCE { p, q, g, y }`, is this library's own choice (there is no equally simple
traditional single-blob public-key format -- OpenSSL's splits the domain parameters into
a SubjectPublicKeyInfo AlgorithmIdentifier, which this library doesn't model yet).
Signatures serialize as the standard `Dss-Sig-Value ::= SEQUENCE { r INTEGER, s INTEGER }`
(RFC 3279).

## Methods

### `DSA()`

Constructs a DSA algorithm instance; keySizes() accepts exactly 1024, 2048, and 3072
bits (each selecting its FIPS 186-4 subgroup order N: 160, 256, and 256 respectively).

### `ERetCode generateKeyPair(SKeySize keySize, SKeyPair& out) override`

### `ERetCode checkPrivateKey(const IPrivateKeyPtr& key) const override`

### `IPublicKeyPtr createPublicKey(const SReadOnlyByteSpan& keyData) const override`

### `IPrivateKeyPtr createPrivateKey(const SReadOnlyByteSpan& keyData) const override`

### `IAsymmetricContextPtr createContext() const override`

## Example

Generates a 2048-bit DSA key pair, stores the private half, and reloads it. generateKeyPair() produces fresh domain parameters too, and the serialized private key carries p, q and g with it, so nothing else has to be kept alongside it.

```cpp
DSA dsa;

SKeyPair pair;
if (dsa.generateKeyPair(SKeySize(2048), pair) != ERET_OK) {
    return;         // ERET_AGAIN here means only "call it again"
}

COctet stored;
if (pair.privateKey->serialize(stored) != ERET_OK) {
    return;
}

// .toSpan() is needed here: IAsymmetric's COctet overload is hidden by DSA's own
// override of the span one, so it is reachable only through an IAsymmetricPtr.
IPrivateKeyPtr reloaded = dsa.createPrivateKey(stored.toSpan());
if (!reloaded) {
    return;
}

// createPrivateKey() only parses. checkPrivateKey() is what says the domain parameters and
// the key material agree, and -- unlike generateKeyPair() -- it reports why when they do
// not, since retrying a deserialized key is not a coherent response.
if (dsa.checkPrivateKey(reloaded) != ERET_OK) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/asyms/dsa.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/asyms/dsa.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

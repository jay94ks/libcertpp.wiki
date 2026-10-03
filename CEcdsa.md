# CEcdsa

`#include <certpp/crypto/asyms/ecdsa.hpp>` --- `certpp::crypto` --- implements `IAsymmetric`

ECDSA (FIPS 186-4 / SEC 1) over one of this library's known curves (see EEcKnownCurves:
P-256, P-384, P-521, secp256k1). Sign/verify plus ECDH key agreement (RFC 5903 /
SP 800-56A, via IAsymmetricContext::deriveSharedSecret() -- see its own doc comment on
this class's context for the shared secret's format and its timing caveat); no encryption
operation, so createEncrypter()/createDecrypter() always report ERET_NOTSUP. keySizes()
accepts exactly one size: the chosen curve's fixed field width (256/384/521 bits).

Key agreement lives on this class rather than a separate CEcdh for two reasons: an ECDH
key pair over a prime curve *is* an ECDSA key pair (RFC 5480's id-ecPublicKey
SubjectPublicKeyInfo, with the same curve OID, serves both), so splitting them would mean
two EAsymmetrics enumerators describing one encoded key; and a context already carries
several unrelated operations for one key type where the algorithm supports them (RSA's
sign/verify alongside createEncrypter()/createDecrypter()). The practical consequence is
that one generated key pair can be bound to one context and used for both.

Public keys serialize as a SEC1 uncompressed point (0x04 || X || Y). Private keys
serialize as this library's own DER layout,
`SEQUENCE { version INTEGER (0), d INTEGER, publicKey OCTET STRING }` (there is no
equally simple traditional single-blob layout -- RFC 5915's ECPrivateKey wraps its curve
OID and public point in explicit context tags this library doesn't model yet). Signatures
serialize as the standard `Ecdsa-Sig-Value ::= SEQUENCE { r INTEGER, s INTEGER }`
(RFC 3279/SEC 1).

## Methods

### `explicit CEcdsa(EEcKnownCurves which)`

- **`which`** --- The known curve to run ECDSA over.

### `ERetCode generateKeyPair(SKeySize keySize, SKeyPair& out) override`

### `ERetCode checkPrivateKey(const IPrivateKeyPtr& key) const override`

### `IPublicKeyPtr createPublicKey(const SReadOnlyByteSpan& keyData) const override`

### `IPrivateKeyPtr createPrivateKey(const SReadOnlyByteSpan& keyData) const override`

### `IAsymmetricContextPtr createContext() const override`

## Example

Agrees an RFC 5903 shared secret over P-256 and turns it into a session key. Key agreement lives on the ECDSA class because a prime-curve ECDH key pair *is* an ECDSA key pair -- the same context would sign with this key too -- and the x-coordinate it yields is not a key until HKDF has run over it. The scalar multiplication is not constant-time; prefer X25519 where the protocol lets you choose.

```cpp
// given: const IPublicKeyPtr& peerKey, const SReadOnlyByteSpan& info
CEcdsa ecdsa(ECURVE_P256);      // one instance per curve; keySizes() accepts only 256
SKeyPair mine;
if (ecdsa.generateKeyPair(SKeySize(256), mine) != ERET_OK) {
    return;
}

IAsymmetricContextPtr ctx = ecdsa.createContext();
ctx->keyPair(mine);

uint8_t secret[66];
SByteSpan shared(secret, sizeof(secret));
if (ctx->deriveSharedSecret(peerKey, shared) != ERET_OK) {
    return;
}

// shared.size is the curve's field width, not sizeof(secret).
uint8_t sessionKey[32];
ERetCode eRet = CHkdf::derive(EHASH_SHA256, SReadOnlyByteSpan(),
    SReadOnlyByteSpan(shared.data, shared.size), info,
    SByteSpan(sessionKey, sizeof(sessionKey)));
CSecure::zero(shared);
if (eRet != ERET_OK) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/asyms/ecdsa.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/asyms/ecdsa.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

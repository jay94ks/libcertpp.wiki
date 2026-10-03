# CGost3410

`#include <certpp/crypto/asyms/gost3410.hpp>` --- `certpp::crypto` --- implements `IAsymmetric`

GOST R 34.10-2012 (RFC 7091) over one of this library's GOST parameter sets (see
EEcKnownCurves's ECURVE_GOST* entries). Sign/verify only -- GOST R 34.10 has no
encryption operation, so createEncrypter()/createDecrypter() always report ERET_NOTSUP,
and its VKO key agreement (RFC 7836 section 4.3) isn't implemented either, so
deriveSharedSecret() reports ERET_NOTSUP too. keySizes() accepts exactly one size: the
parameter set's nominal 256 or 512 bits.

This is *not* ECDSA with a different curve, and reusing CEcdsa's math would silently
produce signatures nothing else accepts. The differences, all from RFC 7091 section 6:

- s = (r*d + k*e) mod q, with no modular inversion of k, where ECDSA has
  s = k^-1 * (z + r*d) mod q.
- verification recovers C = z1*P + z2*Q with z1 = s*e^-1 and z2 = -r*e^-1 mod q, where
  ECDSA inverts s instead of the hash.
- the hash becomes an integer by its own rule (step 2): e is the hash *vector* read as an
  integer, which for a Streebog digest in stream order means reading it little-endian --
  not ECDSA's leftmost-bits big-endian truncation. And an e of zero is replaced by 1
  rather than left alone.

Serialization, all per RFC 9215 (byte orders verified against that document's own
appendix D test certificates, since this is where an implementation that only ever talks
to itself goes undetected):

- Public keys: `x || y`, each a fixed-width *little-endian* integer of the parameter
  set's half-width (32 or 64 bytes), i.e. 64 or 128 bytes total (RFC 9215 section 2.4) --
  not a SEC1 point, and not big-endian like every other key in this library.
- Signatures: `s || r`, each a fixed-width *big-endian* integer of the same half-width
  (RFC 9215 section 2.3) -- note both that s comes first and that these halves are
  big-endian while the public key's are little-endian. There is no DER
  `SEQUENCE { r, s }` wrapper as there is for ECDSA.
- Private keys: d as a fixed-width little-endian integer of the half-width, matching the
  public key's coordinate order; the corresponding public point is re-derived as d*P on
  import rather than stored alongside.

## Methods

### `explicit CGost3410(EEcKnownCurves which)`

- **`which`** --- The GOST parameter set to run GOST R 34.10-2012 over; must be one of EEcKnownCurves's ECURVE_GOST* entries.

### `ERetCode generateKeyPair(SKeySize keySize, SKeyPair& out) override`

### `ERetCode checkPrivateKey(const IPrivateKeyPtr& key) const override`

### `IPublicKeyPtr createPublicKey(const SReadOnlyByteSpan& keyData) const override`

### `IPrivateKeyPtr createPrivateKey(const SReadOnlyByteSpan& keyData) const override`

### `IAsymmetricContextPtr createContext() const override`

## Example

Verifies a GOST R 34.10-2012 signature made by someone else. Every byte order here is a trap: the public key is x || y with each half *little*-endian, while the signature is s || r -- s first -- with each half *big*-endian and no DER SEQUENCE wrapper. This is not ECDSA with a different curve, and the digest must come from Streebog.

```cpp
// given: const SReadOnlyByteSpan& peerKey, const SReadOnlyByteSpan& signature, const SReadOnlyByteSpan& streebog256Digest
CGost3410 gost(ECURVE_GOST256B);

// 64 bytes for a 256-bit parameter set: two 32-byte little-endian coordinates (RFC 9215
// 2.4), not a SEC1 uncompressed point.
IPublicKeyPtr peer = gost.createPublicKey(peerKey);
if (!peer) {
    return;
}

// Verification needs the public half only, so bind it with no private key beside it.
IAsymmetricContextPtr ctx = gost.createContext();
ctx->keyPair(peer, nullptr);

// 64 bytes of s || r, each big-endian. deriveSharedSecret() reports ERET_NOTSUP here --
// VKO key agreement is not implemented.
if (ctx->verify(streebog256Digest, signature) != ERET_OK) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/asyms/gost3410.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/asyms/gost3410.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

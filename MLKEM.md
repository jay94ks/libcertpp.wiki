# MLKEM

`#include <certpp/crypto/kems/mlkem.hpp>` --- `certpp::crypto` --- implements `IKem`

ML-KEM (FIPS 203) as an IKem, for all three parameter sets -- one instance per set, the
same arrangement CEcdsa has across its curves. This is the shape most callers should
prefer; CMlKem, above, is the algorithm underneath it, and this class
implements nothing itself beyond key objects, size bookkeeping and the CSPRNG draws.

keySizes() accepts exactly one size, and it is the parameter set's own number (512, 768 or
1024) rather than a modulus width or a claimed security strength. ML-KEM has no size that
can be scaled: the three sets differ in the module rank k and four other parameters, and
512/768/1024 are names. Passing the number keeps generateKeyPair() usable the way every
other IAsymmetric/IKem in this library is, without inventing a figure that looks like it
means something it doesn't.

Keys serialize as FIPS 203's own byte encodings and nothing more -- a public key is the
encapsulation key (800/1184/1568 bytes), a private key the decapsulation key
(1632/2400/3168). Since a decapsulation key embeds its own encapsulation key,
IKemPrivateKey::publicKey() reads it out rather than recomputing it. The
SubjectPublicKeyInfo wrapping that a certificate needs is not here; see
docs/pqc-review.md's Phase 6.

This is also the layer where randomness enters. CMlKem::generateKeyPair()/encapsulate()
take their seeds and message as parameters so they can be driven from a test vector;
IKemContext::encapsulate() has no such parameter, so this class draws from CRng and is the
only part of the ML-KEM implementation that does.

## Methods

### `static bool paramsOf(EKems which, SMlKemParams& out)`

Maps an EKems value to the parameter set it names.

- **`which`** --- The parameter set to look up.
- **`out`** --- Receives the parameter set on success; untouched otherwise.

**Returns:** true if which is one of the three ML-KEM members of EKems.

### `explicit MLKEM(EKems which)`

Constructs an ML-KEM instance for one parameter set; keySizes() accepts exactly that
set's number. An unrecognized value yields an instance whose keySizes() is empty and
whose every operation fails, rather than an exception -- IKem::builtIn() returns null
for such a value and is the way this is normally reached.

- **`which`** --- The parameter set to run.

### `inline const SMlKemParams& params() const`

**Returns:** The parameter set this instance runs.

### `ERetCode generateKeyPair(SKeySize keySize, SKemKeyPair& out) override`

### `ERetCode checkPrivateKey(const IKemPrivateKeyPtr& key) const override`

### `IKemPublicKeyPtr createPublicKey(const SReadOnlyByteSpan& keyData) const override`

### `IKemPrivateKeyPtr createPrivateKey(const SReadOnlyByteSpan& keyData) const override`

### `IKemContextPtr createContext() const override`

## Example

Encapsulates a fresh shared secret to a peer's ML-KEM-768 public key. encapsulate() chooses the secret itself -- there is no plaintext to supply -- and both output spans come back narrowed, so the ciphertext to transmit is ciphertext.size bytes long, not sizeof(ct).

```cpp
// given: const SReadOnlyByteSpan& info
MLKEM kem(EKEM_MLKEM768);
SKemKeyPair pair;
if (kem.generateKeyPair(SKeySize(768), pair) != ERET_OK) {
    return;         // 768 is the set's name, and the only size keySizes() accepts
}

IKemContextPtr ctx = kem.createContext();
ctx->keyPair(pair.publicKey, nullptr);  // encapsulating needs the public half alone

uint8_t ct[SMlKemParams::maxCiphertextBytes()], ss[32];
SByteSpan ciphertext(ct, sizeof(ct));
SByteSpan sharedSecret(ss, sizeof(ss));
if (ctx->encapsulate(ciphertext, sharedSecret) != ERET_OK) {
    return;
}

// The secret is not a key, and decapsulate() succeeding on the far side proves nothing
// about the ciphertext -- bind both to the transcript through the KDF.
uint8_t key[32];
ERetCode eRet = CHkdf::derive(EHASH_SHA256, SReadOnlyByteSpan(),
    SReadOnlyByteSpan(sharedSecret.data, sharedSecret.size), info,
    SByteSpan(key, sizeof(key)));
CSecure::zero(sharedSecret);
if (eRet != ERET_OK) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/kems/mlkem.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/kems/mlkem.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

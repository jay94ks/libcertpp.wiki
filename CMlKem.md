# CMlKem

`#include <certpp/crypto/kems/mlkem.hpp>` --- `certpp::crypto`

ML-KEM (FIPS 203) and the K-PKE scheme underneath it, over raw byte spans.

This is the algorithm itself, with no opinion about key objects or contexts, so it can be
driven straight from a test vector. The `IKem`/`IKemContext` interface
(`certpp/crypto/kem.hpp`) is the shape most callers should prefer; this class is what sits
behind it, and is public because the raw-span form is genuinely useful on its own -- for
interoperability testing, for a caller that already owns its buffers, and for anyone who
needs K-PKE rather than the KEM.

The structure follows the standard. K-PKE is an IND-CPA public-key encryption scheme, and
ML-KEM is the Fujisaki-Okamoto transform applied to it, which is what upgrades it to
IND-CCA2. The FO part is small but carries all the subtlety:

`decapsulate()` derives a shared secret from the recovered message, then **re-encrypts** and
compares against the ciphertext it was given. If they differ it returns `J(z || ciphertext)`
instead -- a secret derived from the private key's own rejection seed. This is *implicit
rejection*: a malformed ciphertext yields a well-formed but unrelated shared secret rather
than an error, so an attacker learns nothing about whether their ciphertext decrypted.
Reporting failure there, or skipping the re-encryption, would reduce ML-KEM to the
chosen-ciphertext-breakable scheme underneath it. That is why `decapsulate()` has no failure
mode for a bad ciphertext at all -- only for a structurally wrong-sized one.

Validated against NIST's ACVP vectors for all three parameter sets, including the
`modified ciphertext` decapsulation cases that exercise exactly that rejection path.

## Methods

### `static bool generateKeyPair( const SMlKemParams& params, const SReadOnlyByteSpan& d, const SReadOnlyByteSpan& z, const SByteSpan& ek, const SByteSpan& dk )`

ML-KEM.KeyGen_internal (FIPS 203 Algorithm 16): expands two 32-byte seeds into an
encapsulation and a decapsulation key.

- **`params`** --- The parameter set.
- **`d`** --- The 32-byte key-generation seed.
- **`z`** --- The 32-byte implicit-rejection seed, retained inside the decapsulation key.
- **`ek`** --- Receives params.ekBytes() bytes.
- **`dk`** --- Receives params.dkBytes() bytes.

**Returns:** true on success; false if params is not a FIPS 203 set or a span is the wrong size.

### `static bool encapsulate( const SMlKemParams& params, const SReadOnlyByteSpan& ek, const SReadOnlyByteSpan& message, const SByteSpan& ciphertext, const SByteSpan& sharedSecret )`

ML-KEM.Encaps_internal (FIPS 203 Algorithm 17): derives a shared secret from a 32-byte
message and wraps it for the holder of the matching decapsulation key.

Takes the message explicitly rather than drawing it internally, so it can be driven from
a test vector. **A caller outside the tests must pass fresh CSPRNG output**: reusing a
message reuses the shared secret.

- **`params`** --- The parameter set.
- **`ek`** --- The encapsulation key, params.ekBytes() bytes.
- **`message`** --- The 32-byte message.
- **`ciphertext`** --- Receives params.ciphertextBytes() bytes.
- **`sharedSecret`** --- Receives 32 bytes.

**Returns:** true on success; false if params is not a FIPS 203 set or a span is the wrong size.

### `static bool decapsulate( const SMlKemParams& params, const SReadOnlyByteSpan& dk, const SReadOnlyByteSpan& ciphertext, const SByteSpan& sharedSecret )`

ML-KEM.Decaps_internal (FIPS 203 Algorithm 18): recovers the shared secret, falling back
to the implicit-rejection secret when the ciphertext does not re-encrypt to itself.

Succeeds for any correctly-sized ciphertext, valid or not -- see this class's own doc
comment for why that is the required behaviour rather than a missing check.

- **`params`** --- The parameter set.
- **`dk`** --- The decapsulation key, params.dkBytes() bytes.
- **`ciphertext`** --- The ciphertext, params.ciphertextBytes() bytes.
- **`sharedSecret`** --- Receives 32 bytes.

**Returns:** true on success; false only if params is invalid or a span is the wrong size.

### `static bool checkEncapsulationKey( const SMlKemParams& params, const SReadOnlyByteSpan& ek )`

Reports whether an encapsulation key is well formed: the right length, and with every
12-bit segment of its encoded t-hat below q.

FIPS 203 requires this before using a key received from elsewhere, because ByteDecode at
d=12 reduces mod q and would otherwise silently accept an encoding no encoder could have
produced.

- **`params`** --- The parameter set.
- **`ek`** --- The candidate encapsulation key.

**Returns:** true if params is a FIPS 203 set and ek is usable under it.

### `static bool checkDecapsulationKey( const SMlKemParams& params, const SReadOnlyByteSpan& dk )`

Reports whether a decapsulation key is well formed: the right length, and with its
embedded H(ek) actually matching the encapsulation key it carries.

- **`params`** --- The parameter set.
- **`dk`** --- The candidate decapsulation key.

**Returns:** true if params is a FIPS 203 set and dk is usable under it.

### `static bool kpkeKeyGen( const SMlKemParams& params, const SReadOnlyByteSpan& d, const SByteSpan& ekPke, const SByteSpan& dkPke )`

K-PKE.KeyGen (FIPS 203 Algorithm 13), the IND-CPA scheme ML-KEM is built on. Exposed for
interoperability testing; a caller wanting a KEM wants generateKeyPair().

- **`params`** --- The parameter set.
- **`d`** --- The 32-byte seed.
- **`ekPke`** --- Receives params.ekBytes() bytes.
- **`dkPke`** --- Receives params.dkPkeBytes() bytes.

**Returns:** true on success; false if params is not a FIPS 203 set or a span is the wrong size.

### `static bool kpkeEncrypt( const SMlKemParams& params, const SReadOnlyByteSpan& ekPke, const SReadOnlyByteSpan& message, const SReadOnlyByteSpan& randomness, const SByteSpan& ciphertext )`

K-PKE.Encrypt (FIPS 203 Algorithm 14).

This is IND-CPA only: it offers no protection against a chosen-ciphertext attack, which
is what the KEM above adds. Do not use it directly to encrypt anything.

- **`params`** --- The parameter set.
- **`ekPke`** --- The K-PKE encapsulation key.
- **`message`** --- The 32-byte message.
- **`randomness`** --- 32 bytes of encryption randomness.
- **`ciphertext`** --- Receives params.ciphertextBytes() bytes.

**Returns:** true on success; false if params is not a FIPS 203 set or a span is the wrong size.

### `static bool kpkeDecrypt( const SMlKemParams& params, const SReadOnlyByteSpan& dkPke, const SReadOnlyByteSpan& ciphertext, const SByteSpan& message )`

K-PKE.Decrypt (FIPS 203 Algorithm 15).

- **`params`** --- The parameter set.
- **`dkPke`** --- The K-PKE decapsulation key.
- **`ciphertext`** --- The ciphertext.
- **`message`** --- Receives the recovered 32-byte message.

**Returns:** true on success; false if params is not a FIPS 203 set or a span is the wrong size.

## Example

Decapsulates a received ciphertext through the raw-span algorithm. decapsulate() returning true says only that the spans were the right size: a corrupted ciphertext yields a well-formed but unrelated shared secret rather than an error, which is the Fujisaki-Okamoto implicit rejection ML-KEM's security rests on. Whether the peer holds the same secret is settled by the transcript MAC that follows, never here.

```cpp
// given: const SReadOnlyByteSpan& dk, const SReadOnlyByteSpan& ciphertext
static constexpr SMlKemParams params = SMlKemParams::mlKem768();

// A decapsulation key that arrived from elsewhere is checked first: this verifies its
// length and that the H(ek) it embeds matches the encapsulation key it carries.
if (!CMlKem::checkDecapsulationKey(params, dk)) {
    return;
}

uint8_t ss[params.sharedSecretBytes()];
if (!CMlKem::decapsulate(params, dk, ciphertext, SByteSpan(ss, sizeof(ss)))) {
    return;         // only a wrong-sized span or a non-FIPS-203 parameter set gets here
}

// Bind ss to the handshake transcript via a KDF; do not compare it against anything to
// decide whether the ciphertext was genuine, and wipe it when the session ends.
CSecure::zero(SByteSpan(ss, sizeof(ss)));
```

---

*Reference generated from [`certpp/crypto/kems/mlkem.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/kems/mlkem.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

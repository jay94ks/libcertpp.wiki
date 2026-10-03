# CDnssecKeys

`#include <certpp/dnssec/keys.hpp>` --- `certpp::dnssec`

Converts between the encodings DNSSEC puts on the wire and the ones this library's
`crypto` module uses.

DNSSEC does not reuse any of the usual encodings. Where X.509 carries a public key as a
SubjectPublicKeyInfo and an ECDSA signature as a DER `SEQUENCE { r, s }`, DNSSEC writes
the bare key material and the bare concatenation `r | s` -- so a DNSKEY cannot be handed
to `IAsymmetric::createPublicKey()` directly, and an RRSIG signature cannot be handed to
`verify()` directly. Specifically:

- **RSA** (RFC 3110): DNS writes an exponent length, then the exponent, then the modulus.
  This library wants a DER `SEQUENCE { INTEGER modulus, INTEGER exponent }` -- note that
  the two even appear in the opposite order.
- **ECDSA** (RFC 6605): DNS writes `x | y`. This library wants the SEC1 uncompressed point,
  which is the same bytes behind an `0x04` prefix.
- **EdDSA** (RFC 8080): DNS writes the raw key and the raw signature, which is already
  what this library wants. These two are pass-throughs, and are handled explicitly rather
  than by falling through a default, so that an algorithm nobody has implemented yet is
  rejected instead of being silently treated as raw.

Every conversion here is purely a re-encoding: nothing is signed, verified or derived, and
no key is generated. What it does do is reject material whose length disagrees with its
algorithm, since a short ECDSA coordinate pair silently reinterpreted as a different split
of x and y would produce a key that verifies nothing.

## Methods

### `static bool asymmetricOf(EDnsAlgorithms which, crypto::EAsymmetrics& out)`

Returns the algorithm enumerator this library uses for a DNSSEC algorithm number.

- **`which`** --- The DNSSEC algorithm number.
- **`out`** --- Receives the corresponding `crypto::EAsymmetrics`.

**Returns:** True if the algorithm is one this library implements.

### `static bool hasherOf(EDnsAlgorithms which, crypto::EHashers& out)`

Returns the hash this DNSSEC algorithm number signs with, which RFC 5702/6605/8080
bind to the algorithm rather than leaving for the signer to choose.

- **`which`** --- The DNSSEC algorithm number.
- **`out`** --- Receives the corresponding `crypto::EHashers`; `EHASH_UNKNOWN` for Ed25519 and Ed448, which hash internally and take the message whole.

**Returns:** True if the algorithm is one this library implements.

### `static bool toPublicKey(const SDnskey& key, crypto::IPublicKeyPtr& out)`

Converts a DNSKEY record into a usable public key.

- **`key`** --- The DNSKEY record.
- **`out`** --- Receives the public key.

**Returns:** True on success; false if the algorithm is unsupported or the key material is malformed or the wrong length for its algorithm.

### `static bool fromPublicKey( const crypto::IPublicKeyPtr& publicKey, EDnsAlgorithms algorithm, uint16_t flags, SDnskey& out )`

Converts a public key into a DNSKEY record.

The algorithm has to be given rather than inferred: several DNSSEC algorithm numbers
share one key type (RSA/SHA-1, RSA/SHA-256 and RSA/SHA-512 all carry the same RSA key,
and differ only in the hash), so a key alone does not determine its DNSSEC number.

- **`publicKey`** --- The public key.
- **`algorithm`** --- The DNSSEC algorithm number to record.
- **`flags`** --- The flags field to record, e.g. `SDnskey::FLAG_ZONE_KEY`.
- **`out`** --- Receives the DNSKEY record.

**Returns:** True on success; false if the algorithm is unsupported or the key does not belong to it.

### `static bool signatureToNative( EDnsAlgorithms algorithm, const SReadOnlyByteSpan& signature, TArray<uint8_t>& out )`

Converts an RRSIG signature into the encoding this library's `verify()` expects.

For ECDSA this turns `r | s` into a DER `SEQUENCE {}`; for RSA
and EdDSA the bytes are already right and are copied through.

- **`algorithm`** --- The DNSSEC algorithm number.
- **`signature`** --- The signature as it appears in RRSIG RDATA.
- **`out`** --- Receives the converted signature; cleared first.

**Returns:** True on success; false if the algorithm is unsupported or the signature is the wrong length for it.

### `static bool signatureFromNative( EDnsAlgorithms algorithm, const SReadOnlyByteSpan& signature, TArray<uint8_t>& out )`

Converts a signature this library produced into the encoding RRSIG RDATA expects.

For ECDSA this turns a DER `SEQUENCE {}` into `r | s`, with each
integer left-padded to the curve's field size -- the padding matters, because a DER
INTEGER drops leading zero octets and RFC 6605 requires a fixed width.

- **`algorithm`** --- The DNSSEC algorithm number.
- **`signature`** --- The signature as this library produced it.
- **`out`** --- Receives the converted signature; cleared first.

**Returns:** True on success; false if the algorithm is unsupported or the signature is malformed.

## Example

Verifies an RRSIG against the DNSKEY that made it. DNSSEC reuses none of X.509's encodings -- a DNSKEY's key material is not a SubjectPublicKeyInfo and an ECDSA RRSIG signature is bare `r | s` rather than a DER SEQUENCE -- so both have to come through these conversions; handing either straight to createPublicKey() or verify() is the bug this class exists to prevent.

```cpp
// given: const SDnskey& key, const SRrsig& sig, const SReadOnlyByteSpan& digest
crypto::EAsymmetrics asymmetric = crypto::EASYM_UNKNOWN;
crypto::IPublicKeyPtr publicKey;
if (!CDnssecKeys::asymmetricOf(sig.algorithm, asymmetric)
    || !CDnssecKeys::toPublicKey(key, publicKey)) {
    return false;               // no implementation for that number, or malformed material
}

TArray<uint8_t> signature;
if (!CDnssecKeys::signatureToNative(sig.algorithm,
        SReadOnlyByteSpan(sig.signature.toPtr(), sig.signature.size()), signature)) {
    return false;               // an ECDSA signature the wrong length for its curve
}

crypto::IAsymmetricPtr algorithm = crypto::IAsymmetric::builtIn(asymmetric);
crypto::IAsymmetricContextPtr context = algorithm ? algorithm->createContext() : nullptr;
if (!context) {
    return false;
}

// Public half only: a verify that somehow reached for a private key fails here rather than
// passing for the wrong reason.
context->keyPair(publicKey, nullptr);

return context->verify(
    digest, SReadOnlyByteSpan(signature.begin(), signature.size())) == ERET_OK;
```

---

*Reference generated from [`certpp/dnssec/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/dnssec/keys.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

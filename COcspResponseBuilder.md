# COcspResponseBuilder

`#include <certpp/x509/ocsp.hpp>` --- `certpp::x509`

Builds an OCSP response (OCSPResponse, RFC 6960 4.2.1) -- the writer side; see
COcspResponse for the reader (the Reader/Writer split CCrlReader/CCrlWriter and
COcspRequest/COcspRequestBuilder already use).

## Methods

### `COcspResponseBuilder()`

Default constructor. status() defaults to EOCSP_INTERNAL (an explicit "not yet
decided" sentinel distinct from EOCSP_OK, so build() never silently succeeds with a
status the caller never actually chose).

### `inline EOcspStatus status() const`

Returns the responseStatus build() will encode.

### `inline COcspResponseBuilder& status(EOcspStatus status)`

Sets the responseStatus to encode via build().

- **`status`** --- The status to set.

**Returns:** A reference to this builder, for chaining.

### `inline const CDistinguishedName& responderName() const`

Returns the responder name build() will embed, if explicitly set.

### `inline COcspResponseBuilder& responderName(const CDistinguishedName& name)`

Overrides the responder name build() embeds, instead of deriving it from the
responder certificate's own subject() -- see build()'s own doc comment.

- **`name`** --- The responder name to set.

**Returns:** A reference to this builder, for chaining.

### `inline const SDateTime& producedAt() const`

Returns the producedAt time build() will encode.

### `inline COcspResponseBuilder& producedAt(const SDateTime& producedAt)`

Sets the producedAt time to encode via build().

- **`producedAt`** --- The time to set.

**Returns:** A reference to this builder, for chaining.

### `inline const TArray<COcspEntry>& entries() const`

Returns this builder's own per-certificate entries added so far.

### `inline const COctet& nonceBytes() const`

Returns the nonce bytes build() will echo back.

### `inline COcspResponseBuilder& nonceBytes(const COctet& nonce)`

Sets the nonce bytes to echo back via build() (RFC 8954) -- a responder typically sets
this from the originating request's own nonceBytes().

- **`nonce`** --- The nonce bytes to echo.

**Returns:** A reference to this builder, for chaining.

### `ERetCode add(const COcspEntry& entry)`

Adds a pre-built entry (e.g. one a responder built directly from a request's own
COcspCertId, without necessarily holding the subject certificate itself) -- replacing
any existing entry for the same certificate, like CCrlWriter::add().

- **`entry`** --- The entry to add.

**Returns:** ERET_OK on success; ERET_INVAL if entry is empty.

### `ERetCode add( const CCert& cert, const CCert& issuer, EOcspEntryStatus status, const SDateTime& thisUpdate, const SDateTime& nextUpdate = SDateTime(), ECrlReasons reason = ECRLR_NONE, const SDateTime& revocationTime = SDateTime(), crypto::EHashers hashAlgo = crypto::EHASH_SHA1 )`

Builds and adds an entry for cert, deriving its COcspCertId via
COcspCertId::make(cert, issuer, hashAlgo, ...) -- a convenience over
add(const COcspEntry&) for a responder that holds the actual certificates.

- **`cert`** --- The certificate this entry answers for.
- **`issuer`** --- cert's own issuing CA certificate.
- **`status`** --- The certificate's status.
- **`thisUpdate`** --- When this status was known to be correct.
- **`nextUpdate`** --- When newer status information will be available, if any.
- **`reason`** --- The revocation reason (meaningful only when status is EOCSPENT_REVOKED).
- **`revocationTime`** --- The revocation time (required when status is EOCSPENT_REVOKED).
- **`hashAlgo`** --- The hash algorithm for the entry's own COcspCertId.

**Returns:** ERetCode indicating success or failure.

### `ERetCode remove(const CCert& cert)`

Removes cert's entry, if present.

- **`cert`** --- The certificate whose entry to remove.

**Returns:** ERET_OK on success; ERET_INVAL if cert has no entry here.

### `ERetCode build(const CCert& responder, COctet& out) const`

Builds and signs a response from this builder's current status()/entries()/
producedAt(), the inverse of COcspResponse::decode(). When status() is EOCSP_OK,
responder must have an attached private key (CCert::privateKey(IPrivateKeyPtr&));
responderName() is used if explicitly set, otherwise derived from responder's own
subject(). When status() is anything else, responder/entries/producedAt are all
ignored entirely -- a non-successful OCSPResponse carries nothing beyond its
responseStatus (RFC 6960 4.2.1), so build() just encodes that single ENUMERATED value.

- **`responder`** --- The responder's own certificate, with its private key attached (ignored when status() != EOCSP_OK).
- **`out`** --- The buffer to receive the encoded, signed response.

**Returns:** ERET_OK on success; ERET_INVAL if status() is EOCSP_OK but producedAt() (or responderName(), with neither it nor responder's own subject() set) is missing; ERET_KEY_EMPTY if responder has no private key attached; ERET_NOTSUP if responder's algorithm can't sign at all; another ERetCode for other failures.

## Example

Produces a responder's answer. status() defaults to EOCSP_INTERNAL rather than EOCSP_OK, so a successful response has to say so explicitly, and build() signs with the responder certificate's attached private key.

```cpp
// given: const CCert& responderCert, const CCert& cert, const CCert& issuer, const COctet& requestNonce, COctet& out
SDateTime thisUpdate = SDateTime::now(true);
SDateTime nextUpdate = thisUpdate;
nextUpdate.year += 1;

COcspResponseBuilder builder;
builder.status(EOCSP_OK)
       .producedAt(thisUpdate)
       .nonceBytes(requestNonce);    // echoed back from the request, unchanged

if (builder.add(cert, issuer, EOCSPENT_GOOD, thisUpdate, nextUpdate) != ERET_OK) {
    return;
}

if (builder.build(responderCert, out) != ERET_OK) {
    return; // ERET_KEY_EMPTY when responderCert has no private key attached
}
// out is a DER OCSPResponse a COcspResponse can decode and verifySignature(responderCert)
```

---

*Reference generated from [`certpp/x509/ocsp.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/ocsp.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# COcspResponse

`#include <certpp/x509/ocsp.hpp>` --- `certpp::x509`

Represents an OCSP response (OCSPResponse, RFC 6960 4.2.1) -- both a reader (decode(), for
a client consuming a responder's answer) and a writer (add()/build(), for a responder
producing one), the same single-class split CCert itself follows for its own
import/export. responseStatus values other than successful (status() != EOCSP_OK) carry no
further data at all (no entries, no signature, no responder) -- see build()'s own doc
comment for how that's handled on encode.

Only the id-pkix-ocsp-basic response type is supported (the only one RFC 6960 defines),
and only ResponderID's byName CHOICE alternative (responderName()) -- byKey is a
decode()-time no-op (responderName() stays empty); the optional BasicOCSPResponse.certs
field (embedded certificates) is never produced and, if present, is skipped on decode().

## Methods

### `COcspResponse()`

Default constructor.

### `COcspResponse(const COcspResponse& other)`

Copy constructor.

- **`other`** --- The object to copy from.

### `COcspResponse(COcspResponse&& other) noexcept`

Move constructor.

- **`other`** --- The object to move from.

### `inline COcspResponse& operator=(const COcspResponse& other)`

Copy assignment operator.

- **`other`** --- The object to copy from.

**Returns:** A reference to this object.

### `inline COcspResponse& operator=(COcspResponse&& other) noexcept`

Move assignment operator.

- **`other`** --- The object to move from.

**Returns:** A reference to this object.

### `inline bool empty() const`

Checks if the OCSP response is empty (never decode()d).

### `inline operator bool() const`

**Returns:** True if the OCSP response is not empty.

### `inline bool operator!() const`

**Returns:** True if the OCSP response is empty.

### `void clear()`

Resets this response to an empty, default state.

### `inline const COctet& rawData() const`

Returns the raw DER-encoded data of the OCSP response.

### `inline EOcspStatus status() const`

Returns the top-level responseStatus (RFC 6960 4.2.1). Only EOCSP_OK carries any
further data (version()/responderName()/producedAt()/entries() are all empty/zero for
any other status).

### `inline uint32_t version() const`

Returns ResponseData.version (0 = v1, the only version RFC 6960 defines).

### `inline const CDistinguishedName& responderName() const`

Returns the responder's own name (ResponderID.byName) -- empty if this response used
ResponderID.byKey instead (not decoded by this class), or hasn't been decoded yet.

### `inline const SDateTime& producedAt() const`

Returns ResponseData.producedAt: when this response was signed.

### `inline const TArray<COcspEntry>& entries() const`

Returns this response's own per-certificate entries (ResponseData.responses).

### `inline const COctet& nonceBytes() const`

Returns the nonce bytes carried in responseExtensions (RFC 8954) -- empty if the
response didn't use one. A client typically compares this against its own request's
nonceBytes() to rule out a replayed response.

### `ERetCode find(const CCert& cert, COcspEntry& out) const`

Finds the entry for cert, if any.

- **`cert`** --- The certificate to search for.
- **`out`** --- The object to store the found entry.

**Returns:** ERET_OK if found (out populated); ERET_INVAL otherwise.

### `ERetCode check(const CCert& cert) const`

Checks cert's status according to this response's entries.

- **`cert`** --- The certificate to check.

**Returns:** ERET_OK if cert's entry says EOCSPENT_GOOD; ERET_ALREADY if EOCSPENT_REVOKED (mirroring CCrlReader::check()'s own convention); ERET_NOTSUP if EOCSPENT_UNKNOWN; ERET_INVAL if cert has no entry here at all, or is itself empty.

### `ERetCode verifySignature(const CCert& responderCert) const`

Verifies this response's signature against responderCert's public key. No-op/fails
for a non-EOCSP_OK response, which carries no signature at all.

- **`responderCert`** --- The certificate whose public key signed this response (the responder's own certificate -- a client would normally also independently validate that this certificate is actually authorized to answer for the certificate in question, which is outside this method's own scope).

**Returns:** ERET_OK if the signature is valid; ERET_INVAL if this response carries no signature to check (status() != EOCSP_OK, or never decode()d); another ERetCode otherwise (e.g. the signature doesn't match).

### `ERetCode decode(const COctet& rawData)`

Decodes an OCSPResponse (RFC 6960 4.2.1) from raw DER data, the inverse of
COcspResponseBuilder::build(). When responseStatus isn't successful (status() !=
EOCSP_OK), there's nothing further to parse (responseBytes is absent by the grammar)
-- version()/responderName()/producedAt()/entries() are simply left at their
default/empty state.

- **`rawData`** --- The raw DER-encoded OCSP response.

**Returns:** ERET_OK on success; ERET_INVAL if rawData is empty; ERET_BADREQ if rawData isn't a well-formed OCSPResponse; ERET_NOTSUP if responseBytes.responseType isn't id-pkix-ocsp-basic (the only response type this library implements).

## Example

The client side. status() is the top-level responseStatus and has to be checked first: any value but EOCSP_OK carries no entries, no responder and no signature at all, so skipping it makes an EOCSP_TRY_LATER read as "this responder knows nothing about my certificate".

```cpp
// given: const COctet& responseDer, const CCert& responderCert, const CCert& cert, const COctet& sentNonce
COcspResponse response;
if (response.decode(responseDer) != ERET_OK) {
    return;
}

if (response.status() != EOCSP_OK) {
    return; // nothing beyond the status: retry, or treat the service as unavailable
}

if (response.verifySignature(responderCert) != ERET_OK) {
    return; // whether responderCert may answer for cert at all is a separate check
}

if (!CSecure::equals(response.nonceBytes().toSpan(), sentNonce.toSpan())) {
    return; // a replay, or an answer to somebody else's request
}

ERetCode rc = response.check(cert);
if (rc == ERET_ALREADY) {
    // cert is revoked
} else if (rc != ERET_OK) {
    return; // ERET_NOTSUP for an unknown certificate, ERET_INVAL for no entry at all
}
```

---

*Reference generated from [`certpp/x509/ocsp.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/ocsp.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

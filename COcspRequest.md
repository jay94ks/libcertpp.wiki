# COcspRequest

`#include <certpp/x509/ocsp.hpp>` --- `certpp::x509`

Represents an OCSP request (OCSPRequest, RFC 6960 4.1.1) -- a reader, parsing a request a
client sent; see COcspRequestBuilder for the writer side (the Reader/Writer split
CCrlReader/CCrlWriter already use).

## Methods

### `inline const COctet& rawData() const`

Returns the raw data of the OCSP request.

### `inline const COctet& nonceBytes() const`

Returns the nonce bytes of the OCSP request.

### `inline const TArray<COcspCertId>& certIds() const`

Returns the certificate IDs included in the OCSP request.

### `inline const CDistinguishedName& requestorName() const`

Returns the requestor's claimed identity (TBSRequest.requestorName), if present and a
directoryName -- empty if absent, or present as some other GeneralName alternative.
Set regardless of whether the request is actually signed; see verifySignature() to
check that independently.

### `bool contains(const CCert& cert) const`

Checks if the OCSP request contains a certificate ID for the specified certificate.

- **`cert`** --- The certificate to check against.

**Returns:** True if the OCSP request contains a certificate ID for the specified certificate, false otherwise.

### `ERetCode decode(const CBuffer& data)`

Decodes the OCSP request from the specified data.

- **`data`** --- The data to decode the OCSP request from.

**Returns:** ERetCode indicating success or failure.

### `inline ERetCode decode(const COctet& rawData)`

Decodes the OCSP request from a COctet, which is what every other decoder in this
module takes -- and what COcspRequestBuilder::build() produces, so without this
overload the module's own writer could not be fed to its own reader without an
intermediate re-wrap.

- **`rawData`** --- The data to decode the OCSP request from.

**Returns:** ERetCode indicating success or failure.

### `ERetCode verifySignature(const CCert& requestorCert) const`

Verifies this request's optionalSignature against requestorCert's public key -- only
meaningful for a request that was actually signed (see requestorName()'s own doc
comment: a present requestorName doesn't by itself mean the request was signed).

- **`requestorCert`** --- The certificate whose public key signed this request (typically the certificate named by requestorName(), though this method doesn't itself check that correspondence).

**Returns:** ERET_OK if the signature is valid; ERET_INVAL if this request carries no signature to check; another ERetCode otherwise (e.g. the signature doesn't match).

## Example

The responder side. decode() takes a CBuffer, not a COctet, and an unsigned request is both legal and the common case -- requestorName() being present is a claim and not evidence, so verifySignature() is what settles it, reporting ERET_INVAL for a request carrying no signature.

```cpp
// given: const CBuffer& requestDer, const CCert& requestorCert, const CCert& cert
COcspRequest request;
if (request.decode(requestDer) != ERET_OK) {
    return;
}

if (!request.requestorName().empty()) {
    if (request.verifySignature(requestorCert) != ERET_OK) {
        return; // unsigned, or not signed by the key requestorCert carries
    }
}

if (!request.contains(cert)) {
    return; // no CertID in this request matches cert
}

if (request.nonceBytes().empty()) {
    return; // no RFC 8954 nonce was sent, so there is nothing to echo back
}
// pass request.nonceBytes() to COcspResponseBuilder::nonceBytes() unchanged
```

---

*Reference generated from [`certpp/x509/ocsp.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/ocsp.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

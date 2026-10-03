# CCrlReader

`#include <certpp/x509/crl.hpp>` --- `certpp::x509`

Represents a reader for Certificate Revocation Lists (CRLs).

## Methods

### `CCrlReader()`

Default constructor initializes the revocation list.

### `CCrlReader(const CCrlReader& other)`

Copy constructor.

- **`other`** --- The object to copy from.

### `CCrlReader(CCrlReader&& other) noexcept`

Move constructor.

- **`other`** --- The object to move from.

### `inline CCrlReader& operator=(const CCrlReader& other)`

Copy assignment operator.

- **`other`** --- The object to copy from.

**Returns:** A reference to this object.

### `inline CCrlReader& operator=(CCrlReader&& other) noexcept`

Move assignment operator.

- **`other`** --- The object to move from.

**Returns:** A reference to this object.

### `inline bool empty() const`

Checks if the CRL reader is empty, i.e., all its data members are in their default states.

**Returns:** True if the CRL reader is empty, false otherwise.

### `inline const COctet& rawData() const`

Returns the raw data of the CRL.

### `inline uint32_t version() const`

Returns the version of the CRL.

### `inline const CDistinguishedName& issuer() const`

Returns the issuer of the CRL.

### `inline const SDateTime& thisUpdate() const`

Returns the thisUpdate timestamp of the CRL.

### `inline const SDateTime& nextUpdate() const`

Returns the nextUpdate timestamp of the CRL.

### `ERetCode decode(const COctet& rawData)`

Decodes the raw data to extract the list of revocation information.

- **`rawData`** --- The raw data containing the CRL.

**Returns:** An error code indicating success or failure.

### `ERetCode encode(COctet& rawData) const`

Encodes the list of revocation information into raw data.

- **`rawData`** --- The object to store the encoded raw data.

**Returns:** An error code indicating success or failure.

### `inline void clear()`

Clears the CRL reader, resetting all its data members to their default states.

### `inline const TArray<CCrlRevokationInfo>& revokations() const`

Returns the list of revocation information.

### `ERetCode find(const CCert& cert, CCrlRevokationInfo& out) const`

Finds the revocation information for the given certificate.

- **`cert`** --- The certificate to search for.
- **`out`** --- The object to store the found revocation information.

**Returns:** An error code indicating success or failure.

### `ERetCode check(const CCert& cert) const`

Checks if the given certificate is revoked according to the CRL.

This answers only "does this CRL list this certificate": it does not verify the CRL's
own signature, nor confirm the CRL was issued by the certificate's issuer. A caller
that needs either must call verifyBy() and compare issuer() itself -- a CRL from an
unrelated CA with a colliding serial number would otherwise produce a verdict about a
certificate it says nothing about.

- **`cert`** --- The certificate to check.

**Returns:** An error code indicating if the certificate is revoked or not.

### `inline const COctet& signature() const`

Returns the raw signature bits from CertificateList.signatureValue, with the BIT STRING
wrapper and its unused-bit count stripped. Its internal format is the signature
algorithm's own, exactly as with CCert::signature().

**Returns:** The signature value, or an empty COctet if no CRL has been decoded.

### `SReadOnlyByteSpan tbsCertList() const`

Returns the exact tbsCertList element the signature was computed over: its complete TLV
(tag and length included), as it appears inside rawData(). These are the original
issuer-produced bytes rather than a re-encoding, for the same reason
CCert::tbsCertificate() is -- the signature covers what the issuer wrote.

**Returns:** The tbsCertList's complete DER element, or an empty span if no CRL has been decoded or its outer structure cannot be walked.

### `ERetCode verifyBy(const CCert& issuer) const`

Verifies this CRL's signature against an issuer certificate's public key.

Like CCert::verifyBy(), this is a single-link signature check only: it does not confirm
that issuer() matches the certificate's subject, nor check thisUpdate()/nextUpdate().

- **`issuer`** --- The certificate whose public key is expected to have signed this CRL.

**Returns:** ERET_OK if the signature verifies; ERET_INVAL if no CRL has been decoded or it carries no signature/tbsCertList; ERET_KEY_EMPTY if the issuer exposes no usable public key; ERET_NOTSUP if the signature algorithm isn't one this library can verify; ERET_HASH_PIPE if hashing failed; otherwise whatever the algorithm's verify() reported.

## Example

Decodes a CRL and asks whether it revokes a certificate. check() only looks the serial up: verifyBy() and the issuer-name comparison are separate and both necessary, since a CRL from an unrelated CA with a colliding serial would otherwise produce a verdict of its own.

```cpp
// given: const COctet& crlDer, const CCert& issuerCert, const CCert& cert
CCrlReader crl;
if (crl.decode(crlDer) != ERET_OK) {
    return;
}

if (crl.verifyBy(issuerCert) != ERET_OK) {
    return; // one signature check, and nothing else -- not thisUpdate()/nextUpdate()
}

if (crl.issuer() != cert.issuer()) {
    return; // a real CRL about some other CA's certificates
}

ERetCode rc = crl.check(cert);
if (rc == ERET_ALREADY) {
    // cert is listed: revoked
} else if (rc != ERET_OK) {
    return; // a genuine error, not a revocation verdict either way
}
```

---

*Reference generated from [`certpp/x509/crl.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/crl.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

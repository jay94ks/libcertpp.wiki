# COcspEntry

`#include <certpp/x509/ocsp.hpp>` --- `certpp::x509`

Represents an OCSP entry.

## Methods

### `COcspEntry()`

Default constructor initializing the OCSP entry with unknown status and no reason.

### `COcspEntry( const COcspCertId& certId, EOcspEntryStatus status = EOCSPENT_UNKNOWN, ECrlReasons reason = ECRLR_NONE, const SDateTime& thisUpdate = SDateTime(), const SDateTime& nextUpdate = SDateTime(), const SDateTime& revocationTime = SDateTime() )`

Constructor initializing the OCSP entry with the given certificate ID, status, reason,
and timing fields.

- **`certId`** --- The certificate ID associated with the OCSP entry.
- **`status`** --- The status of the OCSP entry.
- **`reason`** --- The reason for the OCSP entry's status (meaningful only when status is EOCSPENT_REVOKED).
- **`thisUpdate`** --- The time at which this status was known to be correct (SingleResponse.thisUpdate) -- required for a usable entry.
- **`nextUpdate`** --- The time by which newer status information will be available, if known (SingleResponse.nextUpdate) -- optional.
- **`revocationTime`** --- The time this certificate was revoked (RevokedInfo.revocationTime) -- meaningful (and required for a usable entry) only when status is EOCSPENT_REVOKED.

### `COcspEntry(const COcspEntry& other)`

Copy constructor.

- **`other`** --- The COcspEntry object to copy from.

### `COcspEntry(COcspEntry&& other) noexcept`

Move constructor.

- **`other`** --- The COcspEntry object to move from.

### `inline COcspEntry& operator=(const COcspEntry& other)`

Copy assignment operator.

- **`other`** --- The COcspEntry object to assign from.

**Returns:** Reference to the assigned COcspEntry object.

### `inline COcspEntry& operator=(COcspEntry&& other) noexcept`

Move assignment operator.

- **`other`** --- The COcspEntry object to assign from.

**Returns:** Reference to the assigned COcspEntry object.

### `inline bool empty() const`

Checks if the OCSP entry is empty.

**Returns:** True if the OCSP entry is empty, false otherwise.

### `inline operator bool() const`

Checks if the OCSP entry is not empty.

**Returns:** True if the OCSP entry is not empty, false otherwise.

### `inline bool operator!() const`

Checks if the OCSP entry is empty using the logical NOT operator.

**Returns:** True if the OCSP entry is empty, false otherwise.

### `inline const COcspCertId& certId() const`

Returns the certificate ID associated with the OCSP entry.

### `inline EOcspEntryStatus status() const`

Returns the status of the OCSP entry.

### `inline ECrlReasons reason() const`

Returns the reason for the OCSP entry's status.

### `inline const SDateTime& thisUpdate() const`

Returns the time at which this entry's status was known to be correct
(SingleResponse.thisUpdate).

### `inline const SDateTime& nextUpdate() const`

Returns the time by which newer status information will be available, if known
(SingleResponse.nextUpdate) -- SDateTime::isZero() when absent.

### `inline const SDateTime& revocationTime() const`

Returns the time this certificate was revoked (RevokedInfo.revocationTime).
Meaningful only when status() == EOCSPENT_REVOKED.

### `inline bool isFor(const CCert& cert) const`

Checks if the OCSP entry is for the specified certificate.

- **`cert`** --- The certificate to check against.

**Returns:** True if the OCSP entry is for the specified certificate, false otherwise.

### `static ERetCode decode(const COctet& rawData, COcspEntry& out)`

Decodes a complete SingleResponse SEQUENCE TLV (RFC 6960 4.2.1) into out.

- **`rawData`** --- The complete SingleResponse TLV bytes.
- **`out`** --- The object to store the decoded entry.

**Returns:** ERetCode indicating success or failure.

### `ERetCode encode(COctet& rawData) const`

Encodes this entry as a complete SingleResponse SEQUENCE TLV (RFC 6960 4.2.1).

- **`rawData`** --- The buffer to receive the encoded TLV.

**Returns:** ERET_OK on success; ERET_INVAL if certId()/thisUpdate() (or, for a revoked entry, revocationTime()) aren't set.

## Example

One SingleResponse out of a response. status() is the only field always meaningful: revocationTime()/reason() say nothing unless status() is EOCSPENT_REVOKED, and nextUpdate() is optional, reporting SDateTime::isZero() when the responder offered no caching guidance.

```cpp
// given: const COcspResponse& response, const CCert& cert
COcspEntry entry;
if (response.find(cert, entry) != ERET_OK) {
    return; // this response carries no entry for cert
}

if (entry.status() == EOCSPENT_REVOKED) {
    if (entry.revocationTime().isZero()) {
        return; // a revoked entry with no revocationTime is malformed
    }
    // entry.reason() is ECRLR_NONE when the responder gave no reason code
    return;
}

if (entry.status() != EOCSPENT_GOOD) {
    return; // EOCSPENT_UNKNOWN: this responder does not answer for cert
}

if (entry.nextUpdate().isZero()) {
    return; // good, but with no stated horizon -- do not cache the answer
}
// entry.thisUpdate() is when the status was known correct, and is always present
```

---

*Reference generated from [`certpp/x509/ocsp.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/ocsp.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

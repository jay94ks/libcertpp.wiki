# CCrlRevokationInfo

`#include <certpp/x509/crl.hpp>` --- `certpp::x509`

Represents revocation information for a certificate in a CRL.

## Methods

### `CCrlRevokationInfo()`

Default constructor initializes the timestamp and reason.

### `CCrlRevokationInfo(const CCrlRevokationInfo& other)`

Copy constructor.

- **`other`** --- The object to copy from.

### `CCrlRevokationInfo(CCrlRevokationInfo&& other)`

Move constructor.

- **`other`** --- The object to move from.

### `inline CCrlRevokationInfo& operator=(const CCrlRevokationInfo& other)`

Copy assignment operator.

- **`other`** --- The object to copy from.

**Returns:** A reference to this object.

### `inline CCrlRevokationInfo& operator=(CCrlRevokationInfo&& other)`

Move assignment operator.

- **`other`** --- The object to move from.

**Returns:** A reference to this object.

### `static ERetCode decode(const COctet& rawData, CCrlRevokationInfo& info)`

Decodes the raw data to extract revocation information.

- **`rawData`** --- The raw data containing the revocation information.
- **`info`** --- The object to store the decoded revocation information.

**Returns:** An error code indicating success or failure.

### `ERetCode encode(COctet& rawData) const`

Encodes the revocation information into raw data.

- **`rawData`** --- The object to store the encoded raw data.

**Returns:** An error code indicating success or failure.

### `inline bool empty() const`

Checks if the revocation information is empty.

### `inline const COctet& rawData() const`

Returns the raw data of the revocation information.

### `inline const COctet& serialNumber() const`

Returns the serial number of the revoked certificate.

### `inline const SDateTime& timestamp() const`

Returns the timestamp of the revocation.

### `inline ECrlReasons reason() const`

Returns the reason for the revocation.

### `ERetCode isFor(const CCert& cert) const`

Checks if the revocation information is for the given certificate.

- **`cert`** --- The certificate to check.

**Returns:** An error code indicating success or failure.

## Example

Finds a certificate's own entry in a CRL, which is what carries the revocation time and reason. reason() is ECRLR_NONE for an entry with no cRLReason extension: that is an absent reason code, not a weaker revocation.

```cpp
// given: const CCrlReader& crl, const CCert& cert
CCrlRevokationInfo info;
if (crl.find(cert, info) != ERET_OK) {
    return; // not listed in this CRL
}

if (info.timestamp().isZero()) {
    return; // no revocationDate to act on
}

if (info.reason() == ECRLR_KEY_COMPROMISE) {
    // the key itself is compromised, so signatures made before revocationDate are suspect
    // too -- unlike ECRLR_SUPERSEDED, where only the certificate was replaced
}
// info.rawData() is the entry's own DER, as CCrlWriter would re-embed it verbatim
```

---

*Reference generated from [`certpp/x509/crl.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/crl.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

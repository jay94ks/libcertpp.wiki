# CCrlWriter

`#include <certpp/x509/crl.hpp>` --- `certpp::x509`

A class for writing CRLs.

## Methods

### `CCrlWriter()`

Constructs a new CRL writer with default values.

### `CCrlWriter(const CCrlWriter& other)`

Copy constructor.

- **`other`** --- The CRL writer to copy from.

### `CCrlWriter(CCrlWriter&& other) noexcept`

Move constructor.

- **`other`** --- The CRL writer to move from.

### `inline CCrlWriter& operator=(const CCrlWriter& other)`

Copy assignment operator.

- **`other`** --- The CRL writer to copy from.

**Returns:** A reference to this CRL writer.

### `inline CCrlWriter& operator=(CCrlWriter&& other) noexcept`

Move assignment operator.

- **`other`** --- The CRL writer to move from.

**Returns:** A reference to this CRL writer.

### `inline void clear()`

Clears the CRL writer, resetting all its data members to their default states.

### `inline const TArray<CCrlRevokationInfo>& revokations() const`

Returns the list of revocation information.

### `inline uint32_t version() const`

Returns the version of the CRL.

### `inline const CDistinguishedName& issuer() const`

Returns the issuer of the CRL.

### `inline const SDateTime& thisUpdate() const`

Returns the date and time of the last update of the CRL.

### `inline const SDateTime& nextUpdate() const`

Returns the date and time of the next update of the CRL.

### `inline CCrlWriter& version(uint32_t version)`

Sets the version of the CRL.

- **`version`** --- The version to set.

**Returns:** A reference to this CRL writer.

### `inline CCrlWriter& issuer(const CDistinguishedName& issuer)`

Sets the issuer of the CRL.

- **`issuer`** --- The issuer to set.

**Returns:** A reference to this CRL writer. @note The issuer certificate must match the issuer of the CRL.

### `inline CCrlWriter& thisUpdate(const SDateTime& thisUpdate)`

Sets the date and time of the last update of the CRL.

- **`thisUpdate`** --- The date and time to set.

**Returns:** A reference to this CRL writer.

### `inline CCrlWriter& nextUpdate(const SDateTime& nextUpdate)`

Sets the date and time of the next update of the CRL.

- **`nextUpdate`** --- The date and time to set.

**Returns:** A reference to this CRL writer.

### `ERetCode add(const CCert& cert, const SDateTime& when, ECrlReasons reason)`

Adds a new revocation entry to the CRL.

- **`cert`** --- The certificate to revoke.
- **`when`** --- The date and time of revocation.
- **`reason`** --- The reason for revocation.

**Returns:** An error code indicating success or failure.

### `ERetCode remove(const CCert& cert)`

Removes a revocation entry from the CRL.

- **`cert`** --- The certificate to remove from the revocation list.

**Returns:** An error code indicating success or failure.

### `ERetCode build(const CCert& issuer, COctet& out)`

Builds the CRL.

- **`issuer`** --- The issuer certificate.
- **`out`** --- The output buffer to store the built CRL.

**Returns:** An error code indicating success or failure.

## Example

Issues a CRL. build() signs with the issuer certificate's attached private key, so that certificate must be one privateKey(IPrivateKeyPtr&) was called on; issuer() is optional and, when set, must equal that certificate's own subject() rather than naming anything else.

```cpp
// given: const CCert& caCert, const CCert& revokedCert, COctet& out
CCrlWriter writer;
writer.version(1)                     // v2, the version a CRL with extensions needs
      .issuer(caCert.subject())
      .thisUpdate(SDateTime::now(true));

SDateTime nextUpdate = writer.thisUpdate();
nextUpdate.year += 1;
writer.nextUpdate(nextUpdate);

if (writer.add(revokedCert, SDateTime::now(true), ECRLR_KEY_COMPROMISE) != ERET_OK) {
    return;
}

if (writer.build(caCert, out) != ERET_OK) {
    return; // ERET_KEY_EMPTY when caCert carries no private key to sign with
}
// out is a DER CertificateList a CCrlReader can decode and verifyBy(caCert)
```

---

*Reference generated from [`certpp/x509/crl.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/crl.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

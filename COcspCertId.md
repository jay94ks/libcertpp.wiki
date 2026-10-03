# COcspCertId

`#include <certpp/x509/ocsp.hpp>` --- `certpp::x509`

A class representing an OCSP certificate identifier.

## Methods

### `COcspCertId()`

Default constructor.

### `COcspCertId( const COctet& serialNumber, const COctet& issuerKeyHash, const COctet& issuerNameHash, crypto::EHashers hashAlgo)`

Parameterized constructor.

- **`serialNumber`** --- The serial number of the certificate.
- **`issuerKeyHash`** --- The issuer key hash of the certificate.
- **`issuerNameHash`** --- The issuer name hash of the certificate.
- **`hashAlgo`** --- The hash algorithm used for the issuer key and name hashes.

### `COcspCertId(const COcspCertId& other)`

Copy constructor.

- **`other`** --- The COcspCertId object to copy from.

### `COcspCertId(COcspCertId&& other)`

Move constructor.

- **`other`** --- The COcspCertId object to move from.

### `inline COcspCertId& operator=(const COcspCertId& other)`

Copy assignment operator.

- **`other`** --- The COcspCertId object to copy from.

**Returns:** Reference to this object.

### `inline COcspCertId& operator=(COcspCertId&& other)`

Move assignment operator.

- **`other`** --- The COcspCertId object to move from.

**Returns:** Reference to this object.

### `inline bool empty() const`

Checks if this COcspCertId object is empty.

**Returns:** True if the object is empty, false otherwise.

### `inline operator bool() const`

Boolean conversion operator.

**Returns:** True if the object is not empty, false otherwise.

### `inline bool operator!() const`

Logical NOT operator.

**Returns:** True if the object is empty, false otherwise.

### `inline const COctet& serialNumber() const`

Returns the serial number of the certificate.

### `inline const COctet& issuerKeyHash() const`

Returns the issuer key hash of the certificate.

### `inline const COctet& issuerNameHash() const`

Returns the issuer name hash of the certificate.

### `inline crypto::EHashers hashAlgo() const`

Returns the hash algorithm used for the issuer key and name hashes.

### `static ERetCode make(const CCert& cert, COcspCertId& out)`

Creates a COcspCertId object for the given certificate, deriving the issuer's name
hash from cert's own issuer() field and the issuer's key hash from cert's own
AuthorityKeyIdentifier extension (id-ce-authorityKeyIdentifier)'s keyIdentifier --
which, per RFC 5280 4.2.1.1 method 1 (the convention this library's own CAkiExtensionBuilder
follows, and by far the most common one in practice), already *is* the SHA-1 hash of
the issuer's SubjectPublicKeyInfo.subjectPublicKey -- exactly what OCSP's issuerKeyHash
needs. Always uses SHA-1 (EHASH_SHA1), matching that convention; use the other make()
overload (which takes the issuer's own certificate directly) for any other hash
algorithm, or when cert has no usable AuthorityKeyIdentifier.

- **`cert`** --- The certificate to create the OCSP Cert ID for.
- **`out`** --- The resulting COcspCertId object.

**Returns:** ERET_OK on success; ERET_INVAL if cert is empty; ERET_NOTSUP if cert has no AuthorityKeyIdentifier extension with a keyIdentifier to use.

### `static ERetCode make(const CCert& cert, const CCert& issuer, crypto::EHashers hashAlgo, COcspCertId& out)`

Creates a COcspCertId object for cert, hashing issuer's own Name and
SubjectPublicKeyInfo.subjectPublicKey directly with hashAlgo -- the fully general form
(RFC 6960 4.1.1), correct for any hash algorithm and not dependent on cert carrying any
particular extension.

- **`cert`** --- The certificate to create the OCSP Cert ID for.
- **`issuer`** --- cert's own issuing CA certificate.
- **`hashAlgo`** --- The hash algorithm to use for issuerNameHash/issuerKeyHash.
- **`out`** --- The resulting COcspCertId object.

**Returns:** ERET_OK on success; ERET_INVAL if cert/issuer is empty; ERET_NOTSUP if hashAlgo isn't one this library can hash with.

### `static ERetCode decode(const COctet& rawData, COcspCertId& out)`

Decodes a complete CertID SEQUENCE TLV (RFC 6960 4.1.1) into out.

- **`rawData`** --- The complete CertID TLV bytes.
- **`out`** --- The object to store the decoded certificate ID.

**Returns:** ERetCode indicating success or failure.

### `ERetCode encode(COctet& rawData) const`

Encodes this certificate ID as a complete CertID SEQUENCE TLV (RFC 6960 4.1.1).

- **`rawData`** --- The buffer to receive the encoded TLV.

**Returns:** ERetCode indicating success or failure.

### `bool equals(const COcspCertId& other) const`

Checks if this COcspCertId object is equal to another.

- **`other`** --- The COcspCertId object to compare with.

**Returns:** True if the objects are equal, false otherwise.

### `bool isFor(const CCert& cert) const`

Checks if this COcspCertId object is for the given certificate.

- **`cert`** --- The certificate to check against.

**Returns:** True if this COcspCertId is for the given certificate, false otherwise.

### `inline bool operator==(const COcspCertId& other) const`

Equality operator.

- **`other`** --- The COcspCertId object to compare with.

**Returns:** True if the objects are equal, false otherwise.

### `inline bool operator!=(const COcspCertId& other) const`

Inequality operator.

- **`other`** --- The COcspCertId object to compare with.

**Returns:** True if the objects are not equal, false otherwise.

## Example

Identifies a certificate to a responder by hashes of its issuer's name and key. The one- argument make() lifts the issuerKeyHash out of the certificate's own AuthorityKeyIdentifier and is SHA-1 only; the general form hashes the issuer certificate itself and always works.

```cpp
// given: const CCert& cert, const CCert& issuer
COcspCertId id;
if (COcspCertId::make(cert, id) != ERET_OK) {
    // ERET_NOTSUP: no AuthorityKeyIdentifier keyIdentifier to reuse, so hash the issuer's
    // own Name and SubjectPublicKeyInfo.subjectPublicKey directly (RFC 6960 4.1.1).
    if (COcspCertId::make(cert, issuer, EHASH_SHA256, id) != ERET_OK) {
        return;
    }
}

if (!id.isFor(cert)) {
    return;
}

COctet der;
if (id.encode(der) != ERET_OK) {
    return;
}
// der is a complete CertID SEQUENCE TLV, the exact inverse of COcspCertId::decode()
```

---

*Reference generated from [`certpp/x509/ocsp.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/ocsp.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

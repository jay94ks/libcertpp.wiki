# CCert

`#include <certpp/x509/cert.hpp>` --- `certpp::x509`

Represents an X.509 certificate.

## Methods

### `CCert()`

Constructs an empty X.509 certificate.

### `CCert(const CCert& other)`

Copy constructor for the X.509 certificate.

- **`other`** --- The certificate to copy from.

### `CCert(CCert&& other)`

Move constructor for the X.509 certificate.

- **`other`** --- The certificate to move from.

### `CCert& operator=(const CCert& other)`

Copy assignment operator for the X.509 certificate.

- **`other`** --- The certificate to copy from.

**Returns:** A reference to the assigned certificate.

### `CCert& operator=(CCert&& other)`

Move assignment operator for the X.509 certificate.

- **`other`** --- The certificate to move from.

**Returns:** A reference to the assigned certificate.

### `static bool signsMessageDirectly(crypto::EAsymmetrics which)`

Whether an algorithm's sign()/verify() take the message itself rather than a
pre-computed digest -- Ed25519/Ed448 (which hash internally, twice, with different
prefixes) and all three ML-DSA parameter sets (which derive mu from the message and
then hash a lattice commitment).

This exists as one function rather than four copies of the predicate because four
places have to agree about it -- CCert::verifyBy(), CCrlReader::verifyBy() and both
OCSP verifySignature()s -- and a site that misses an entry does not fail to compile or
fail loudly: it hands the raw TBS bytes to a hash-then-sign verify as though they were
a digest, or hands a digest to ML-DSA and signs that 32-byte string instead of the
message. Both were real bugs in this library's own history (see verifyBy()'s comment
on OCSP), and both are invisible to a self-signed round trip.

Note what it is deliberately not: a test of _sigHashAlgo == EHASH_UNKNOWN. That value
is also what resolveSigAlgo() leaves behind for an OID absent from SIG_ALGOS, so the
two cases are indistinguishable there and an unrecognized algorithm must fail closed
instead. The decision is made from the verifying key's own algorithm().

Public because a caller signing or verifying through this library faces the same
choice and must not reimplement the predicate -- see the paragraph above on what
happens to the site that gets it wrong.

- **`which`** --- The algorithm of the key that will sign or verify.

**Returns:** True if sign()/verify() take the message, false if they take a digest.

### `ERetCode importDer(const COctet& data)`

Imports the X.509 certificate from DER-encoded raw data (a ".cer"/".crt"/".der"
file's contents -- a bare Certificate, not PEM text and not a PKCS#7/PKCS#12
container). Always parsed as DER, per the X.509 profile.

Only fields this class exposes a getter for are populated. issuerUniqueID/
subjectUniqueID and the TBSCertificate-embedded copy of the signature algorithm are
read past but not retained. Every extension's raw extnValue is kept (see
extensionOf()); KeyUsage (id-ce-keyUsage) is additionally interpreted into keyUsages().
keyAlgo()/signAlgo() fall back to the dotted-decimal OID text (and the algorithm
identifiers publicKey()/createHasher() resolve against internally stay unresolved) for
an algorithm this library doesn't implement -- that alone does not fail the importDer,
since the rest of the certificate's data is still valid. publicKey() itself isn't
built until first called (see its own doc comment); any private key previously
attached via privateKey(IPrivateKeyPtr&) is cleared, since it was for whatever
certificate was imported before this call, not this one.

- **`data`** --- The raw DER certificate data.

**Returns:** ERET_OK on success; ERET_INVAL if data is empty; ERET_BADREQ if data isn't a well-formed X.509 Certificate.

### `ERetCode importPem(const COctet& data)`

Imports the X.509 certificate from PEM-encoded raw data (a ".pem" file's
contents). The file may hold more than one "-----BEGIN ... -----" block -- the first
CERTIFICATE block found becomes this certificate; any other block (typically a private
key, e.g. "RSA PRIVATE KEY"/"PRIVATE KEY"/"EC PRIVATE KEY") is tried as this
certificate's own private key afterward, best-effort -- a key block that's absent,
unsupported, or simply isn't this certificate's own key pair just leaves privateKey()
unset rather than failing the importFrom.

@note This is a convenience over CPemChainFormat (x509/chain/pem.hpp), which owns this
library's PEM handling: the file is loaded as the container it is, and the first entry
is taken. One consequence is worth knowing: a PEM file is read whole, so a *structurally
broken* block anywhere in it (a missing "-----END", a body that isn't base64) fails the
import, where an earlier version of this method stopped scanning at that point and
silently reported success with whatever it had already found.

- **`data`** --- The raw PEM certificate data.

**Returns:** ERET_OK on success; ERET_INVAL if data is empty; ERET_BADREQ if no CERTIFICATE block is found, a block is structurally broken, or a CERTIFICATE block isn't a well-formed X.509 Certificate; ERET_NOTSUP if the file carries a password-encrypted private-key block (which has no password to be opened with here).

### `ERetCode importFrom(const SReadOnlyByteSpan& data, ECertFormat format = ECERT_AUTO)`

Imports the X.509 certificate from raw data in the specified format. With the
default ECERT_AUTO, the format is detected from data itself (see detectCertFormat()'s
own doc comment) -- ECERT_DER/ECERT_PEM can still be passed explicitly to skip that
detection.

- **`data`** --- The raw certificate data.
- **`format`** --- The format of the certificate data (default is AUTO).

**Returns:** ERET_OK on success; ERET_INVAL if data is empty; ERET_BADREQ if data isn't a well-formed X.509 Certificate.

### `void reset()`

Resets the X.509 certificate to an empty state.

### `inline bool empty() const`

Checks if the certificate is empty.

**Returns:** True if the certificate is empty, false otherwise.

### `inline operator bool() const`

Checks if the certificate is valid.

**Returns:** True if the certificate is valid, false otherwise.

### `inline bool operator!() const`

Checks if the certificate is not valid.

**Returns:** True if the certificate is not valid, false otherwise.

### `inline const COctet& rawData() const`

Gets the raw certificate data.

**Returns:** The raw certificate data.

### `inline const CDistinguishedName& subject() const`

Gets the subject name of the certificate.

**Returns:** The subject name.

### `inline const CString& subjectStr() const`

Gets the subject name of the certificate as a string.

**Returns:** The subject name as a string.

### `inline const CDistinguishedName& issuer() const`

Gets the issuer name of the certificate.

**Returns:** The issuer name.

### `inline const CString& issuerStr() const`

Gets the issuer name of the certificate as a string.

**Returns:** The issuer name as a string.

### `inline const COctet& thumbprint() const`

Gets the thumbprint of the certificate: the SHA-1 digest of the whole raw DER
certificate (rawData()), matching the conventional meaning of "thumbprint"/
"fingerprint" in most certificate tooling.

**Returns:** The thumbprint.

### `inline const COctet& signature() const`

Gets the raw signature bits from Certificate.signatureValue -- the signature
itself, with the BIT STRING wrapper and its unused-bit count already stripped. Its
internal format is the signature algorithm's own: a bare big-endian integer for RSA,
a DER Dss-Sig-Value/Ecdsa-Sig-Value SEQUENCE for DSA/ECDSA, R||S for EdDSA.

**Returns:** The signature value, or an empty COctet if this certificate was never imported.

### `SReadOnlyByteSpan tbsCertificate() const`

Returns the exact TBSCertificate element the signature was computed over: its
complete TLV (tag and length included), as it appears inside rawData().

This is the span to hash when verifying by hand. It is deliberately the original bytes
rather than a re-encoding of the parsed fields -- re-encoding would silently "repair"
any encoding quirk the issuer actually signed, and the signature covers the issuer's
bytes, not this library's idea of them.

**Returns:** The TBSCertificate's complete DER element, or an empty span if this certificate was never imported or its outer structure cannot be walked.

### `ERetCode verifyBy(const CCert& issuer) const`

Verifies this certificate's own signature against an issuer certificate's public
key -- i.e. answers "did this issuer sign this certificate?".

This is a single-link check and nothing more: it does not walk a chain, match issuer
and subject names, check validity dates, or enforce BasicConstraints/KeyUsage. A caller
building a validator supplies all of that itself; see docs/architecture.md's scope note.
Pass *this as the issuer to check a self-signed certificate.

- **`issuer`** --- The certificate whose public key is expected to have signed this one.

**Returns:** ERET_OK if the signature verifies; ERET_INVAL if either certificate is empty or this one carries no signature/TBS to check; ERET_KEY_EMPTY if the issuer exposes no usable public key; ERET_NOTSUP if this certificate's signature algorithm isn't one this library can verify (an unregistered OID, an id-RSASSA-PSS whose parameters didn't parse, or an RSASSA-PSS whose maskGenAlgorithm/trailerField this library's verifyPss() can't express -- see rsaPssParams()); ERET_HASH_PIPE if hashing failed; otherwise whatever the algorithm's own verify() reported, with a plain mismatch distinguishable from an error.

### `inline const CString& keyAlgo() const`

Gets the key algorithm of the certificate.

**Returns:** The key algorithm.

### `inline const CString& signAlgo() const`

Gets the signature algorithm of the certificate.

**Returns:** The signature algorithm.

### `inline bool rsaPssParams(SRsaPssParams& outValue) const`

Gets the RSASSA-PSS parameters (RFC 4055 3.1) this certificate's own signature
was produced with, for an id-RSASSA-PSS signatureAlgorithm whose parameters parsed.

A field the DER omitted because it equals its ASN.1 default is reported as that
default, not as "absent": under DER a field equal to its default has to be left out,
so the two are the same statement. verifyBy() already applies these itself; this is for
a caller that wants to inspect or re-verify by hand.

- **`outValue`** --- Receives the parameters. Left untouched if this returns false.

**Returns:** true if this certificate's signature algorithm is RSASSA-PSS and its parameters were parsed; false for any other algorithm (including an id-RSASSA-PSS whose parameters were malformed, which leaves signAlgo() resolved but the signature unverifiable).

### `inline const COctet& keyAlgoParams() const`

Gets the key algorithm parameters of the certificate: the content octets of
SubjectPublicKeyInfo.algorithm.parameters (e.g. an EC key's namedCurve OID content, or
a DSA key's Dss-Parms {} content), not including that field's own tag/length.
Empty when the algorithm's parameters are NULL (RSA) or absent (Ed25519/Ed448/X25519).

**Returns:** The key algorithm parameters.

### `inline const COctet& rawPublicKey() const`

Gets the public key of the certificate: the content octets of
SubjectPublicKeyInfo.subjectPublicKey (the BIT STRING's packed bits, not including its
unused-bits count octet) -- e.g. an RSA key's DER RSAPublicKey SEQUENCE, an EC key's
raw point encoding, or a DSA key's DER INTEGER y.

**Returns:** The public key.

### `inline const COctet& rawPrivateKey() const`

Gets the private key of the certificate.

**Returns:** The private key. @note to check the certificate has private key, check this returns non-empty.

### `crypto::IPublicKeyPtr publicKey() const`

Gets the public key of the certificate as an IPublicKeyPtr.

**Returns:** A pointer to the public key.

### `crypto::IPrivateKeyPtr privateKey() const`

Gets the private key of the certificate as an IPrivateKeyPtr.

**Returns:** A pointer to the private key. @note to check the certificate has private key, check this returns non-null.

### `ERetCode privateKey(crypto::IPrivateKeyPtr& inKey)`

Sets the private key of the certificate.

- **`inKey`** --- A pointer to the private key to set.

**Returns:** The result code of the operation. @note The private key must be compatible with the certificate's public key.

### `inline const COctet& serialNumber() const`

Gets the serial number of the certificate.

**Returns:** The serial number.

### `inline const SDateTime& notBefore() const`

Gets the not before date of the certificate.

**Returns:** The not before date.

### `inline const SDateTime& notAfter() const`

Gets the not after date of the certificate.

**Returns:** The not after date.

### `inline uint16_t keyUsages() const`

Gets the certificate's key usages: a bitwise combination of EKeyUsages flags,
decoded from the KeyUsage extension (id-ce-keyUsage) if present. EKUSE_NONE if the
certificate has no KeyUsage extension (or none of its bits are set).

**Returns:** The key usages.

### `ERetCode subjectKeyIdentifier(COctet& out) const`

Gets the subject key identifier of the certificate.

- **`out`** --- The output subject key identifier.

**Returns:** The result code of the operation.

### `ERetCode authorityKeyIdentifier(COctet& out) const`

Gets the authority key identifier of the certificate.

- **`out`** --- The output authority key identifier.

**Returns:** The result code of the operation.

### `ERetCode extensionOf(const char* oid, IExtensionPtr& out) const`

Gets the extension of the certificate by its OID.

- **`oid`** --- The OID of the extension to retrieve.
- **`out`** --- The octet of the extension value in DER format.

**Returns:** The result code of the operation.

### `ERetCode extensionOf(const wchar_t* oid, IExtensionPtr& out) const`

Gets the extension of the certificate by its OID.

- **`oid`** --- The OID of the extension to retrieve.
- **`out`** --- The octet of the extension value in DER format.

**Returns:** The result code of the operation.

### `template<typename T> inline ERetCode extensionOf(const TString<T>& oid, IExtensionPtr& out) const`

Gets the extension of the certificate by its OID.

- **`oid`** --- The OID of the extension to retrieve.
- **`out`** --- The output buffer for the extension value.

**Returns:** The result code of the operation.

### `template<typename TExtension> inline std::shared_ptr<TExtension> extension() const`

Gets a specific extension by its concrete IExtension subclass (e.g.
CBasicConstraintsExtension), looked up by that class's own OID and downcast to it.
@tparam TExtension A concrete IExtension subclass exposing a static OID member.

**Returns:** A shared pointer to the extension, or null if the certificate has no extension with that OID.

### `bool equals(const CCert& other) const`

Compares this certificate with another for equality.

- **`other`** --- The other certificate to compare with.

**Returns:** True if the certificates are equal, false otherwise.

### `crypto::IHasherPtr createHasher() const`

Creates a hasher for the digest algorithm this certificate's signature
algorithm (signAlgo()) uses -- push the data to be signed/verified through it, then
pass the result to createAsymmetricContext()'s sign()/verify(). Null if signAlgo()
wasn't resolved to a supported digest (an algorithm this library doesn't implement, or
a hash-less/self-hashing scheme like Ed25519/Ed448).

**Returns:** A pointer to the hasher, or null.

### `crypto::IAsymmetricContextPtr createAsymmetricContext() const`

Creates an asymmetric context for the certificate's public key, and its
attached private key (privateKey()) if one has been set via
privateKey(IPrivateKeyPtr&) -- ready for sign() as well as verify() in that case.

**Returns:** A pointer to the asymmetric context.

### `ERetCode sign(const SReadOnlyByteSpan& digest, SByteSpan& signature) const`

Signs the given digest using the certificate's private key.

- **`digest`** --- The digest to sign.
- **`signature`** --- The output buffer for the signature.

**Returns:** The result code of the operation.

### `ERetCode verify(const SReadOnlyByteSpan& digest, const SReadOnlyByteSpan& signature) const`

Verifies the given digest against the provided signature using the certificate's public key.

- **`digest`** --- The digest to verify.
- **`signature`** --- The signature to verify.

**Returns:** The result code of the operation.

### `ERetCode signData(const SReadOnlyByteSpan& data, SByteSpan& signature) const`

Signs the given data using the certificate's private key.

- **`data`** --- The data to sign.
- **`signature`** --- The output buffer for the signature.

**Returns:** The result code of the operation.

### `ERetCode verifyData(const SReadOnlyByteSpan& data, const SReadOnlyByteSpan& signature) const`

Verifies the given signature against the provided data using the certificate's public key.

- **`data`** --- The data that was signed.
- **`signature`** --- The signature to verify.

**Returns:** The result code of the operation.

### `ERetCode exportDer(COctet& output) const`

Exports the certificate in DER format.

- **`output`** --- The output buffer for the DER-encoded certificate.

**Returns:** The result code of the operation. @note This does not export private key.

### `ERetCode exportPem(COctet& output, bool includePrivateKey = false) const`

Exports the certificate in PEM format.
@note A convenience over CPemChainFormat (x509/chain/pem.hpp), which owns this
library's PEM handling: this certificate is saved as a one-entry container.

- **`output`** --- The output buffer for the PEM-encoded certificate.
- **`includePrivateKey`** --- Whether to also include privateKey() (if attached), as a "<ALGO> PRIVATE KEY" block -- works for every algorithm this library implements (see CPemChainFormat::appendPrivateKeyBlock() for which label each one gets, and the interoperability caveat for Ed25519/Ed448/X25519, which have no traditional-format PEM convention of their own). **The key is written in the clear**; PEM has no encryption.

**Returns:** The result code of the operation.

### `ERetCode exportAs(COctet& output, bool includePrivateKey = false, ECertFormat format = ECERT_DER) const`

Exports the certificate in the specified format (DER or PEM).
@note Named exportAs(), not export() -- `export` is a reserved C++ keyword (still
reserved even after the export-template feature it originally named was removed, and
reused by C++20 modules), so it can't be used as a method name here.

- **`output`** --- The output buffer for the certificate in the specified format.
- **`includePrivateKey`** --- Whether to include the private key in the output.
- **`format`** --- The format to export the certificate in (ECERT_DER or ECERT_PEM; ECERT_AUTO is not a meaningful export format and returns ERET_NOTSUP).

### `static ERetCode exportPkcs8PrivateKey(const crypto::IPrivateKeyPtr& key, COctet& out)`

Wraps a private key as a PKCS#8 PrivateKeyInfo (RFC 5208 section 5), the
algorithm-independent encoding every container format -- PKCS#12's
`pkcs8ShroudedKeyBag` included -- stores a private key in.

Static, and taking a bare key rather than reading `privateKey()`, because that is what
the callers need: `CPfxFormat` has a key out of an `SCertEntry` with no certificate
attached to it. It lives on `CCert` because this is where the OID tables and the
per-algorithm conversions already are -- `importPem()`'s own PKCS#8 handling is the
exact inverse of this -- and splitting them across two classes would be two copies of
the same table.

The encoding per algorithm, since PKCS#8's "privateKey OCTET STRING" means a different
thing for each and getting one wrong produces a blob that only this library reads:
RSA wraps the PKCS#1 RSAPrivateKey directly with NULL parameters; DSA wraps a bare
INTEGER x, with p/q/g as the AlgorithmIdentifier's Dss-Parms parameters; EC wraps a
SEC1 ECPrivateKey (RFC 5915), with the curve OID as the parameters; and
Ed25519/Ed448/X25519 wrap a further DER-encoded OCTET STRING around the raw seed, with
no parameters at all (RFC 8410 section 7).

- **`key`** --- The key to wrap; must not be null.
- **`out`** --- Receives the DER-encoded PrivateKeyInfo.

**Returns:** ERET_OK, ERET_INVAL if key is null, ERET_NOTSUP if the key's algorithm has no PKCS#8 encoding this library writes (the ML-DSA parameter sets, whose PKCS#8 form is a CHOICE of seed and expanded key that this library's own key blob is neither of), or ERET_KEY_FORMAT if the key does not serialize to the shape its algorithm should.

### `static ERetCode importPkcs8PrivateKey( const SReadOnlyByteSpan& data, crypto::IPrivateKeyPtr& out )`

Reads a PKCS#8 PrivateKeyInfo back into a key, the exact inverse of
exportPkcs8PrivateKey().

Unlike `tryAttachPrivateKey()`, which guesses at a blob's shape by trying it under one
certificate's own algorithm until something parses, this resolves the algorithm from
the PrivateKeyInfo's own AlgorithmIdentifier -- which is what lets a key bag in a
PKCS#12 container be read before it is known which certificate it pairs with.

One wrinkle worth knowing about: this library's native DSA key blob carries the public
value y, and a PKCS#8 DSA key does not. It is recovered as `g^x mod p`, which is
correct but costs a modular exponentiation -- so a DSA key is noticeably slower to read
than to write.

- **`data`** --- The DER-encoded PrivateKeyInfo.
- **`out`** --- Receives the key.

**Returns:** ERET_OK, ERET_BADREQ if data is not a well-formed PrivateKeyInfo, ERET_NOTSUP if its algorithm is not one this library implements, or ERET_KEY_FORMAT if the key material inside does not parse under that algorithm.

## Nested types

- `struct CCert::SKeyAlgo` --- Represents the key algorithm information for the certificate.
- `struct CCert::SSigAlgo` --- Represents the signature algorithm information for the certificate.
- `struct CCert::SSigHashOid` --- One (hash, OID) pair in a signature-OID-by-family lookup table.
- `struct CCert::SSpkiFields` --- The SubjectPublicKeyInfo fields decodeSubjectPublicKeyInfo() reads out of an encoded SPKI -- grouped into one struct rather than five out-parameters because both CCert::importDer() and CCertRequest::decode() want the whole set, and a five-argument call is exactly where two call sites quietly end up passing them in different orders.

## Example

Parses a DER certificate and reads the fields callers reach for first. importDer() also succeeds for an algorithm this library cannot resolve -- keyAlgo()/signAlgo() then hold the raw OID text and publicKey() is null, so check the key before using it rather than after.

```cpp
// given: const COctet& der
CCert cert;
if (cert.importDer(der) != ERET_OK) {
    return;
}

CName cn;
if (cert.subject().tryGet(ENAME_CN, cn)) {
    // cn holds the subject common name
}

if (!cert.publicKey()) {
    // An algorithm this library does not implement: keyAlgo() is its dotted-decimal OID,
    // every other parsed field is still good, and no signature work is possible.
    return;
}

// notBefore()/notAfter() are just data -- nothing in CCert compares them against a clock.
if (cert.keyUsages() & EKUSE_KEY_CERT_SIGN) {
    // this certificate's key is allowed to sign other certificates
}
```

---

*Reference generated from [`certpp/x509/cert.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/cert.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

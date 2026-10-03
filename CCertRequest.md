# CCertRequest

`#include <certpp/x509/csr.hpp>` --- `certpp::x509`

A PKCS#10 certification request (RFC 2986) -- a CSR -- as parsed from DER or PEM.

    CertificationRequest ::= SEQUENCE {
        certificationRequestInfo CertificationRequestInfo,
        signatureAlgorithm       AlgorithmIdentifier,
        signature                BIT STRING }

    CertificationRequestInfo ::= SEQUENCE {
        version       INTEGER { v1(0) },
        subject       Name,
        subjectPKInfo SubjectPublicKeyInfo,
        attributes    [0] IMPLICIT Attributes }

**importDer()/importPem() verify the self-signature before reporting success.** A CSR is
signed by the very key it carries, and that self-signature is the *only* thing a CSR
attests: proof that whoever produced it holds the private half of subjectPKInfo. A request
whose signature doesn't check proves nothing at all, so there is no "parsed but
unverified" state to get into here -- unlike a certificate, whose fields are still
meaningful to a caller that can't reach the issuer's key, every field of a CSR is an
unauthenticated claim without that signature. For the same reason a request signed with an
algorithm this library cannot verify is rejected (ERET_NOTSUP) rather than imported
unchecked. verify() is public as well, for a caller that wants to re-run the check by hand
or over certificationRequestInfo() itself.

What a verified CSR does **not** establish is that any of its content should be granted:
see CCertBuilder::subjectFrom() for the CA-side half of that.

## Constants

- `static constexpr const char* OID_EXTENSION_REQUEST = "1.2.840.113549.1.9.14"` --- PKCS#9's extensionRequest attribute OID (RFC 2985 5.4.2) -- the attribute whose single value is an `Extensions` SEQUENCE, i.e. the mechanism by which a requester asks for a SubjectAlternativeName, a KeyUsage and so on. Its contents are decoded into this object's own extension list, reachable through extensionOf()/extension().

## Methods

### `CCertRequest() = default`

Constructs an empty certification request.

### `ERetCode importDer(const COctet& data)`

Imports the certification request from DER-encoded raw data, verifying its
self-signature before reporting success (see this class's own doc comment on why that
isn't optional). Always parsed as DER.

`version` must be v1 (0), the only version RFC 2986 defines, and the
`attributes [0]` field must be present -- it is not OPTIONAL, so a request that omits
it entirely is malformed even when it has no attributes to carry (the empty case is
encoded as a present-but-empty SET). This object is left empty on any failure.

- **`data`** --- The raw DER certification request data.

**Returns:** ERET_OK on success; ERET_INVAL if data is empty; ERET_BADREQ if data isn't a well-formed PKCS#10 CertificationRequest; ERET_KEY_EMPTY if subjectPKInfo doesn't yield a usable public key; ERET_NOTSUP if the signature algorithm isn't one this library can verify; otherwise whatever the verification itself reported, a plain signature mismatch included.

### `ERetCode importPem(const COctet& data)`

Imports the certification request from PEM-encoded raw data. The first
"CERTIFICATE REQUEST" or "NEW CERTIFICATE REQUEST" block found (RFC 7468 specifies the
former; the latter is an older label still emitted by some tooling) is decoded via
importDer(); any other block is ignored, unlike CCert::importPem(), which tries a
second block as its own private key -- a CSR's private key is by definition not part
of the request and has no field here to attach to.

- **`data`** --- The raw PEM certification request data.

**Returns:** ERET_OK on success; ERET_INVAL if data is empty; ERET_BADREQ if no certification-request block is found or it isn't well-formed; otherwise importDer()'s own codes.

### `ERetCode importFrom(const SReadOnlyByteSpan& data, ECertFormat format = ECERT_AUTO)`

Imports the certification request from raw data in the specified format. With
the default ECERT_AUTO the format is detected from data itself (the presence of PEM's
own "-----BEGIN " marker), exactly as CCert::importFrom() detects it.

- **`data`** --- The raw certification request data.
- **`format`** --- The format of the data (default is AUTO).

**Returns:** ERET_OK on success; otherwise importDer()/importPem()'s own codes.

### `void reset()`

Resets this certification request to an empty state.

### `inline bool empty() const`

Checks if this certification request is empty.

**Returns:** True if it is empty, false otherwise.

### `inline operator bool() const`

Checks if this certification request holds a request.

**Returns:** True if it is not empty, false otherwise.

### `inline bool operator!() const`

Checks if this certification request is empty.

**Returns:** True if it is empty, false otherwise.

### `inline const COctet& rawData() const`

Gets the raw DER certification request data, exactly as imported.

**Returns:** The raw data.

### `inline uint32_t version() const`

Gets the request's version. Always 0 (v1) -- importDer() rejects anything else,
since RFC 2986 defines no other value.

**Returns:** The version.

### `inline const CDistinguishedName& subject() const`

Gets the subject name the request asks to be certified under.

**Returns:** The subject name.

### `inline const CString& subjectStr() const`

Gets the subject name as a string.

**Returns:** The subject name as a string.

### `inline const CString& keyAlgo() const`

Gets the public-key algorithm's display name, falling back to the OID's own
dotted-decimal text for an algorithm this library doesn't implement.

**Returns:** The key algorithm.

### `inline const CString& signAlgo() const`

Gets the signature algorithm's display name, falling back to the OID's own
dotted-decimal text for an algorithm this library doesn't implement.

**Returns:** The signature algorithm.

### `inline const COctet& keyAlgoParams() const`

Gets the content octets of subjectPKInfo.algorithm.parameters (e.g. an EC key's
namedCurve OID content, a DSA key's Dss-Parms {} content), not including that
field's own tag/length. Empty when the parameters are NULL (RSA) or absent (RFC 8410).

**Returns:** The key algorithm parameters.

### `inline const COctet& rawPublicKey() const`

Gets the content octets of subjectPKInfo.subjectPublicKey -- the BIT STRING's
packed bits, with its unused-bits count already stripped, in exactly the sense
CCert::rawPublicKey() means it.

**Returns:** The raw public key bits.

### `inline const COctet& signature() const`

Gets the raw signature bits from CertificationRequest.signature, with the BIT
STRING wrapper and its unused-bit count stripped. Its internal format is the signature
algorithm's own, exactly as with CCert::signature().

**Returns:** The signature value.

### `crypto::IPublicKeyPtr publicKey() const`

Gets the requested public key as a live key object, built lazily from
rawPublicKey()/keyAlgoParams() on first call and cached afterwards.

**Returns:** A pointer to the public key, or null if its algorithm isn't one this library implements (in which case importDer() would already have refused the request).

### `inline bool rsaPssParams(SRsaPssParams& outValue) const`

Gets the RSASSA-PSS parameters (RFC 4055 3.1) this request's own signature was
produced with, for an id-RSASSA-PSS signatureAlgorithm whose parameters parsed -- the
same contract CCert::rsaPssParams() documents, defaults included.

- **`outValue`** --- Receives the parameters. Left untouched if this returns false.

**Returns:** true if the signature algorithm is RSASSA-PSS and its parameters were parsed.

### `SReadOnlyByteSpan certificationRequestInfo() const`

Returns the exact CertificationRequestInfo element the signature was computed
over: its complete TLV (tag and length included), as it appears inside rawData().

These are deliberately the original requester-produced bytes rather than a re-encoding
of the parsed fields, for the same reason CCert::tbsCertificate() is -- a re-encode
would silently "repair" any encoding quirk the requester actually signed, and so would
reject a perfectly valid request whose DER this library's own encoder happens to spell
differently.

**Returns:** The CertificationRequestInfo's complete DER element, or an empty span if nothing has been imported or the outer structure cannot be walked.

### `ERetCode verify() const`

Verifies this request's self-signature against the very public key it carries,
i.e. answers "does whoever produced this request hold the private half of the key it
asks to have certified?" -- which is the entire content of a CSR's assurance.

importDer() already calls this and refuses to report success without it, so a
non-empty CCertRequest has always passed; this is exposed for a caller that wants to
re-check by hand, or after mutating nothing but still wanting the statement in its own
code. It says nothing about whether the request *should* be granted.

**Returns:** ERET_OK if the signature verifies; ERET_INVAL if nothing has been imported or there is no signature/CertificationRequestInfo to check; ERET_KEY_EMPTY if the requested key isn't usable; ERET_NOTSUP if the signature algorithm isn't one this library can verify; ERET_HASH_PIPE if hashing failed; otherwise whatever the algorithm's own verify() reported, with a plain mismatch distinguishable from an error.

### `inline const TArray<SCertRequestAttribute>& attributes() const`

Gets every attribute the request carries, in the order they appeared. Empty for
a request with no attributes, which is both legal and common.

**Returns:** The attributes.

### `ERetCode attributeOf(const char* oid, COctet& out) const`

Looks up one attribute's raw `values` content by its type OID.

- **`oid`** --- The attribute type OID to look for.
- **`out`** --- Receives the content octets of that attribute's values SET.

**Returns:** ERET_OK if found; ERET_INVAL if oid is null or no such attribute is present.

### `inline const std::vector<IExtensionPtr>& extensions() const`

Gets every extension the request *asks for*, decoded out of its PKCS#9
extensionRequest attribute (OID_EXTENSION_REQUEST). Empty when the request carries no
such attribute.

These are requests, not facts. A CA must decide each one on its own policy rather than
copying them -- see CCertBuilder::subjectFrom()'s own doc comment.

**Returns:** The requested extensions.

### `ERetCode extensionOf(const char* oid, IExtensionPtr& out) const`

Looks up one requested extension by its OID.

- **`oid`** --- The OID of the extension to retrieve.
- **`out`** --- Receives the extension.

**Returns:** ERET_OK if found; ERET_INVAL if oid is null or no such extension was requested.

### `ERetCode extensionOf(const wchar_t* oid, IExtensionPtr& out) const`

Looks up one requested extension by its OID.

- **`oid`** --- The OID of the extension to retrieve.
- **`out`** --- Receives the extension.

**Returns:** ERET_OK if found; ERET_INVAL if oid is null or no such extension was requested.

### `template<typename T> inline ERetCode extensionOf(const TString<T>& oid, IExtensionPtr& out) const`

Looks up one requested extension by its OID.

- **`oid`** --- The OID of the extension to retrieve.
- **`out`** --- Receives the extension.

**Returns:** ERET_OK if found; ERET_INVAL if no such extension was requested.

### `template<typename TExtension> inline std::shared_ptr<TExtension> extension() const`

Gets a specific requested extension by its concrete IExtension subclass (e.g.
CSanExtension), looked up by that class's own OID and downcast to it -- so a requested
SubjectAlternativeName is read exactly the way one carried by a certificate is.
@tparam TExtension A concrete IExtension subclass exposing a static OID member.

**Returns:** A shared pointer to the extension, or null if the request didn't ask for it.

### `bool equals(const CCertRequest& other) const`

Compares this request with another for equality.

- **`other`** --- The other request to compare with.

**Returns:** True if they are byte-identical DER encodings, false otherwise.

### `ERetCode exportDer(COctet& output) const`

Exports the request in DER format -- the exact raw bytes imported or built.

- **`output`** --- Receives the DER-encoded request.

**Returns:** ERET_OK on success; ERET_INVAL if this request is empty.

### `ERetCode exportPem(COctet& output) const`

Exports the request as a PEM "CERTIFICATE REQUEST" block (RFC 7468).

- **`output`** --- Receives the PEM text.

**Returns:** ERET_OK on success; ERET_INVAL if this request is empty; ERET_NOMEM if the Base64 encoding failed.

### `ERetCode exportAs(COctet& output, ECertFormat format = ECERT_DER) const`

Exports the request in the specified format.
@note Named exportAs() for the same reason CCert::exportAs() is -- `export` is a
reserved C++ keyword.

- **`output`** --- Receives the request in the specified format.
- **`format`** --- The format to export in (ECERT_DER or ECERT_PEM; ECERT_AUTO is not a meaningful export format and returns ERET_NOTSUP).

**Returns:** ERET_OK on success; otherwise exportDer()/exportPem()'s own codes.

## Example

Imports a PKCS#10 request on the CA side. importDer() verifies the self-signature before it reports success, because that signature is the only thing a CSR attests: until it holds every field is an unauthenticated claim, and once it holds they are still only a request.

```cpp
// given: const COctet& csrDer
CCertRequest request;
if (request.importDer(csrDer) != ERET_OK) {
    return; // malformed, or the self-signature did not hold
}

if (!request.publicKey()) {
    return; // an algorithm this library does not implement
}

// The requester proved possession of that key and of nothing else. A requested extension is
// a wish: read the specific one this CA will grant, check it, and decide -- there is
// deliberately no API that copies them into a certificate.
auto san = request.extension<CSanExtension>();
if (san) {
    for (const CGeneralName& name : san->names()) {
        if (name.type() == EGNAME_DNS) {
            // check name.text() against what this requester actually controls
        }
    }
}
```

---

*Reference generated from [`certpp/x509/csr.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/csr.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

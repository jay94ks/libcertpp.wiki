# CCertBuilder

`#include <certpp/x509/cert.hpp>` --- `certpp::x509`

A builder class for constructing X.509 certificates.

## Fields

- `CDistinguishedName issuer`
- `CDistinguishedName subject`
- `COctet serialNumber`
- `SDateTime notBefore`
- `SDateTime notAfter`
- `TArray<IExtensionPtr> extensions`
- `crypto::IPublicKeyPtr subjectKey`
- `crypto::SKeyPair issuerKeyPair`
- `crypto::EHashers digestAlgo = crypto::EHASH_SHA256` --- The digest algorithm to sign the TBSCertificate with. Defaults to EHASH_SHA256, a reasonable, secure default matching most CA tooling's own default today; EHASH_UNKNOWN also falls back to it. Ignored entirely for an Ed25519/Ed448 issuerKeyPair, which is always self-hashing regardless of this field. Not every (issuerKeyPair algorithm, digestAlgo) combination has a defined signature OID -- see build()'s own @return for which ERetCode a mismatch (e.g. EHASH_MD5 with an EC key) produces.
- `bool rsaPss = false` --- Signs with RSASSA-PSS (RFC 8017) instead of EMSA-PKCS1-v1_5. Only meaningful (and only accepted by build()) when issuerKeyPair is RSA; the salt length is always digestAlgo's own digest length, and MGF1 always uses digestAlgo as its own underlying hash.

## Methods

### `ERetCode build(CCert& out) const`

Builds and returns the X.509 certificate based on the provided information.

- **`out`** --- The output parameter that will hold the constructed X.509 certificate.

**Returns:** ERET_OK on success; ERET_INVAL if a required field (subjectKey, issuerKeyPair, issuer, subject, serialNumber) is missing or notBefore/notAfter isn't UTC; ERET_NOTSUP if issuerKeyPair can't sign at all (X25519), or (issuerKeyPair's algorithm, digestAlgo, rsaPss) isn't a combination this library defines a signature OID for; another ERetCode for other failures (e.g. ERET_KEY_ERROR if subjectKey can't be serialized).

### `ERetCode subjectFrom(const CCertRequest& request)`

Takes `subject` and `subjectKey` from a PKCS#10 certification request -- the
CA-side half of a CSR exchange: the requester proved possession of subjectKey by
self-signing the request, and this copies over exactly the two things that proof
covers.

It deliberately copies **nothing else**, and in particular not the request's
requested extensions. A CSR is an unauthenticated wish-list from whoever generated it:
a request's self-signature proves possession of a private key and says nothing
whatsoever about whether its subject name or its requested BasicConstraints/KeyUsage/
SubjectAlternativeName are ones this CA should be willing to certify. Copying
`request.extensions()` into `extensions` wholesale is how a CA issues a CA certificate,
or a certificate for a domain the requester doesn't control, because the requester
asked it to. So there is no method here that does that: a CA that wants a requested
extension reads the specific one it is prepared to grant (via
`request.extension<CSanExtension>()` and friends), validates it against its own policy,
and pushes it onto `extensions` itself -- one explicit decision per extension. The
subject name itself still needs the same scrutiny; this method copies it because a
certificate cannot be issued without one, not because it is trustworthy.

- **`request`** --- The certification request to take the subject name and key from. Its self-signature must already have been verified -- CCertRequest::decode() does that before it ever reports success, so any non-empty CCertRequest has been.

**Returns:** ERET_OK on success; ERET_INVAL if request is empty; ERET_KEY_EMPTY if it exposes no usable public key (an algorithm this library doesn't implement).

## Example

Issues a leaf certificate signed by a CA's key pair. subjectKey is only the key being certified; issuerKeyPair is what signs. build() never attaches a private key to the certificate it hands back, so the subject's own private half has to be set separately.

```cpp
// given: const CCert& caCert, const SKeyPair& caKeyPair, const IPublicKeyPtr& subjectKey, const COctet& serial
CCertBuilder builder;
builder.issuer = caCert.subject();
if (!CDistinguishedName::tryParse(builder.subject, CString("CN=leaf.example.com"))) {
    return;
}

builder.serialNumber = serial;
builder.notBefore = SDateTime::now(true);
builder.notAfter = builder.notBefore;
builder.notAfter.year += 1;

builder.subjectKey = subjectKey;
builder.issuerKeyPair = caKeyPair;
builder.digestAlgo = EHASH_SHA256;

CBasicConstraintsExtensionBuilder bc;
bc.setIsCa(false);

IExtensionPtr bcExt = bc.build();
if (!bcExt) {
    return; // build() reports an unencodable extension with null, and a null entry fails below
}
builder.extensions.add(bcExt);

CCert leaf;
if (builder.build(leaf) != ERET_OK) {
    return;
}
// leaf.verifyBy(caCert) now holds -- which is a statement about one signature and no more
```

---

*Reference generated from [`certpp/x509/cert.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/cert.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

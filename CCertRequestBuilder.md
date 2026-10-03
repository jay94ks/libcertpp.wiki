# CCertRequestBuilder

`#include <certpp/x509/csr.hpp>` --- `certpp::x509`

A builder for PKCS#10 certification requests, mirroring CCertBuilder's own
public-field shape.

The requester's key is supplied as a whole `crypto::SKeyPair` and nothing else: there is
deliberately no way to set a public key to be certified separately from the private key
that signs the request, because a CSR's only purpose is to prove those two are halves of
one pair. build() additionally re-derives the public half from the private one and
compares, so a mismatched pair is refused rather than producing a request that claims a
key it cannot prove -- and since build() always signs, there is no path to an unsigned
request either.

## Fields

- `CDistinguishedName subject`
- `crypto::SKeyPair subjectKeyPair` --- The requester's own key pair: `publicKey` becomes subjectPKInfo and `privateKey` signs the request, proving possession of it. Both halves are required, and build() checks they actually match.
- `TArray<IExtensionPtr> extensions` --- The extensions to *ask* the CA for, encoded as the single value of a PKCS#9 extensionRequest attribute (CCertRequest::OID_EXTENSION_REQUEST). Left empty, no such attribute is written at all, rather than one carrying an empty Extensions SEQUENCE.
- `TArray<SCertRequestAttribute> attributes` --- Any further attributes to carry, beyond the extensionRequest one `extensions` itself produces -- e.g. challengePassword (RFC 2985 5.4.1). Each entry's `values` field is the content octets of that attribute's own `values SET OF ANY`, exactly as CCertRequest hands them back, so a parsed attribute can be copied straight across. An entry with CCertRequest::OID_EXTENSION_REQUEST as its OID is rejected when `extensions` is also non-empty, rather than writing the attribute twice.
- `crypto::EHashers digestAlgo = crypto::EHASH_SHA256` --- The digest algorithm to sign the CertificationRequestInfo with. Defaults to EHASH_SHA256; EHASH_UNKNOWN falls back to it. Ignored entirely for a self-hashing subjectKeyPair (Ed25519/Ed448/ML-DSA). Not every (algorithm, digestAlgo) combination has a defined signature OID -- see build()'s own @return.
- `bool rsaPss = false` --- Signs with RSASSA-PSS (RFC 8017) instead of EMSA-PKCS1-v1_5. Only meaningful (and only accepted by build()) when subjectKeyPair is RSA; the salt length is always digestAlgo's own digest length, and MGF1 always uses digestAlgo as its own underlying hash.

## Methods

### `ERetCode build(CCertRequest& out) const`

Builds and self-signs a certification request from this builder's fields,
handing the result to CCertRequest::importDer() -- so `out` ends up populated exactly
the way a real parse would populate it, *including that parse's own signature
verification*. A request this method reports success for has therefore already been
checked end to end, by the same code path an externally-produced one goes through.

`out` is left empty on any failure.

- **`out`** --- Receives the built request.

**Returns:** ERET_OK on success; ERET_INVAL if subject or subjectKeyPair is missing, or an `extensions`/`attributes` entry is unusable (a null extension, an attribute whose OID can't be encoded, a duplicate extensionRequest); ERET_KEY_ERROR if subjectKeyPair's two halves don't match; ERET_NOTSUP if subjectKeyPair can't sign at all (X25519), or (its algorithm, digestAlgo, rsaPss) isn't a combination this library defines a signature OID for; another ERetCode for other failures.

## Example

Produces a CSR on the requester's side. The key is set as a whole key pair -- subjectKeyPair, never a public key on its own -- because build() signs with the private half to prove it is the match for the public half it embeds, and refuses a mismatched pair with ERET_KEY_ERROR.

```cpp
// given: const SKeyPair& myKeyPair, CCertRequest& out
CCertRequestBuilder builder;
if (!CDistinguishedName::tryParse(builder.subject, CString("CN=example.com"))) {
    return;
}

builder.subjectKeyPair = myKeyPair;
builder.digestAlgo = EHASH_SHA256;

// These are what the CA is *asked* for, carried in a PKCS#9 extensionRequest attribute.
CSanExtensionBuilder san;
san.addName(CGeneralName(EGNAME_DNS, CString("example.com")));

IExtensionPtr sanExt = san.build();
if (!sanExt) {
    return;
}
builder.extensions.add(sanExt);

if (builder.build(out) != ERET_OK) {
    return;
}
// build() handed the result through importDer(), so out's signature has already been checked
```

---

*Reference generated from [`certpp/x509/csr.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/csr.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

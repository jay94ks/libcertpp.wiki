# CGeneralName

`#include <certpp/x509/generalname.hpp>` --- `certpp::x509`

One GeneralName (RFC 5280 4.2.1.6), as used by SubjectAltName,
AuthorityKeyIdentifier.authorityCertIssuer, CRLDistributionPoints' fullName,
AuthorityInformationAccess's accessLocation, and NameConstraints' GeneralSubtree.base.

Only the alternatives realistically seen in commercial certificates are given a typed
accessor (text()/directoryName()); otherName/x400Address/ediPartyName are structurally
rare enough in practice that this class keeps only their raw, still-DER-encoded content
(raw()) rather than modeling OtherName/ORAddress/EDIPartyName in full.

## Methods

### `CGeneralName()`

Constructs an empty (otherName-typed, all-default) GeneralName.

### `CGeneralName(EGeneralNameType type, const CString& text)`

Constructs a text-valued GeneralName (rfc822Name/dNSName/URI/registeredID).

- **`type`** --- The alternative this holds.
- **`text`** --- The decoded text.

### `explicit CGeneralName(const CDistinguishedName& name)`

Constructs a directoryName-valued GeneralName.

- **`name`** --- The decoded X.501 Name.

### `CGeneralName(EGeneralNameType type, const COctet& raw)`

Constructs a raw-valued GeneralName (iPAddress, or an unparsed alternative).

- **`type`** --- The alternative this holds.
- **`raw`** --- The raw content octets.

### `inline EGeneralNameType type() const`

Gets which alternative this GeneralName holds.

**Returns:** The alternative.

### `inline const CString& text() const`

Gets the decoded text, for EGNAME_RFC822/EGNAME_DNS/EGNAME_URI (the string
itself) or EGNAME_REGISTERED_ID (the OID's dotted-decimal text). Empty for every
other alternative.

**Returns:** The decoded text.

### `inline const CDistinguishedName& directoryName() const`

Gets the decoded directory name, for EGNAME_DIRECTORY only. Empty for every
other alternative.

**Returns:** The decoded name.

### `inline const COctet& raw() const`

Gets the raw content octets, for EGNAME_IP_ADDRESS (4 or 16 raw address bytes)
or an alternative this class doesn't otherwise interpret (EGNAME_OTHER/
EGNAME_X400_ADDRESS/EGNAME_EDI_PARTY -- their content, still DER-encoded). Empty for
every other alternative.

**Returns:** The raw content octets.

### `static bool decode(SReadOnlyByteSpan content, uint32_t tagValue, bool constructed, CGeneralName& out)`

Decodes one GeneralName from its outer context-specific tag-length-value.
Best-effort like every other extension parser in this module: false on a malformed or
unrecognized (tag value not 0-8) encoding, leaving out unchanged.

- **`content`** --- The GeneralName's own content octets (i.e. one element read from a GeneralNames SEQUENCE OF GeneralName, via the caller's own asn1::CReader/ asn1::CDecoder::readNextElement()) plus that element's tag.
- **`tagValue`** --- The context-specific tag value (0-8) identifying which alternative.
- **`constructed`** --- Whether that tag was encoded as constructed.
- **`out`** --- Receives the decoded GeneralName.

**Returns:** true on success; false otherwise.

### `static void decodeList(SReadOnlyByteSpan content, TArray<CGeneralName>& out)`

Decodes a GeneralNames (SEQUENCE OF GeneralName) from its outer SEQUENCE's
content octets. Best-effort: an individual GeneralName this class can't decode is
skipped rather than aborting the whole list.

- **`content`** --- The GeneralNames SEQUENCE's own content octets.
- **`out`** --- Receives the decoded list, replacing any content it previously held.

### `bool encode(CBuffer& out) const`

Encodes this GeneralName as its own context-specific tag-length-value (the
inverse of decode()), appending it to out. otherName/x400Address/ediPartyName encode
raw()'s content back out verbatim under a constructed tag, since it was never parsed
further; every other alternative is genuinely re-encoded.

- **`out`** --- The destination array; the encoded TLV is appended to whatever it already holds.

**Returns:** true on success; false if this GeneralName's content can't be encoded (e.g. an OID-shaped text() that isn't well-formed dotted-decimal, or IA5 text containing non-ASCII characters).

### `static bool encodeList(const TArray<CGeneralName>& names, CBuffer& out)`

Encodes a GeneralNames (SEQUENCE OF GeneralName) list, the inverse of
decodeList(), by appending each element's own encode() in order to out. Unlike
decodeList()'s best-effort skipping, a single unencodable element fails the whole call.

- **`names`** --- The names to encode.
- **`out`** --- The destination array; the encoded TLVs are appended to whatever it already holds.

**Returns:** true on success; false if any element failed to encode.

## Example

The CHOICE every name-bearing extension uses, and which constructor to pick matters: a text alternative takes a CString, but iPAddress takes raw address octets (4 or 16 of them) through the COctet constructor -- handing dotted-quad text to the CString one would encode the text.

```cpp
// given: CSanExtensionBuilder& san, const COctet& addressOctets
san.addName(CGeneralName(EGNAME_DNS, CString("example.com")));
san.addName(CGeneralName(EGNAME_URI, CString("https://example.com/")));

if (addressOctets.size() != 4 && addressOctets.size() != 16) {
    return;
}
san.addName(CGeneralName(EGNAME_IP_ADDRESS, addressOctets));

IExtensionPtr ext = san.build();
if (!ext) {
    return; // one of the names above could not be encoded (non-ASCII in an IA5String, say)
}
// ext is a SubjectAlternativeName ready for CCertBuilder::extensions
```

---

*Reference generated from [`certpp/x509/generalname.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/generalname.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

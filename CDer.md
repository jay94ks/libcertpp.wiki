# CDer

`#include <certpp/asn1/der.hpp>` --- `certpp::asn1`

DER encode/decode helpers for arbitrary-precision integers and already-encoded child
values -- the CBigNum-sized equivalent of CEncoder::encodeInteger()/
CDecoder::decodeInteger(), which only handle a plain int64_t. Used by every
crypto::IAsymmetric implementation (RSA/DSA/EC/...) to DER-encode/decode its keys and
signatures, so it lives alongside CEncoder/CDecoder rather than under crypto/.

## Methods

### `static bool appendTlv(TArray<uint8_t>& out, const CTag& tag, SReadOnlyByteSpan content)`

Appends a full DER tag-length-value to out, given an already-built tag and content
octets.

- **`out`** --- The destination array; the encoded TLV is appended to whatever it already holds.
- **`tag`** --- The tag to encode.
- **`content`** --- The content octets to encode.

**Returns:** true on success; false if tag was invalid.

### `static bool appendTlv(CBuffer& out, const CTag& tag, SReadOnlyByteSpan content)`

Appends a full DER tag-length-value to out, given an already-built tag and content
octets. Same as the TArray<uint8_t> overload; used by the x509 extension encoders,
which build into a CBuffer instead.

- **`out`** --- The destination buffer; the encoded TLV is appended to whatever it already holds.
- **`tag`** --- The tag to encode.
- **`content`** --- The content octets to encode.

**Returns:** true on success; false if tag was invalid.

### `static bool appendBigInteger(TArray<uint8_t>& out, const CBigNum& value)`

Appends a DER INTEGER TLV encoding value's magnitude, in two's-complement big-endian
form (a leading 0x00 pad byte is added whenever value's top bit would otherwise read
as negative).

- **`out`** --- The destination array; the encoded TLV is appended to whatever it already holds.
- **`value`** --- The non-negative value to encode.

**Returns:** true on success; false on failure.

### `static bool appendBigInteger(CBuffer& out, const CBigNum& value)`

Appends a DER INTEGER TLV encoding value's magnitude. Same as the TArray<uint8_t>
overload; used by the x509 extension encoders, which build into a CBuffer instead.

- **`out`** --- The destination buffer; the encoded TLV is appended to whatever it already holds.
- **`value`** --- The non-negative value to encode.

**Returns:** true on success; false on failure.

### `static bool appendSequence(TArray<uint8_t>& out, SReadOnlyByteSpan innerContent)`

Appends a DER SEQUENCE TLV wrapping innerContent (the already-encoded concatenation of
the SEQUENCE's members).

- **`out`** --- The destination array; the encoded TLV is appended to whatever it already holds.
- **`innerContent`** --- The SEQUENCE's content octets.

**Returns:** true on success; false on failure.

### `static bool appendSequence(CBuffer& out, SReadOnlyByteSpan innerContent)`

Appends a DER SEQUENCE TLV wrapping innerContent. Same as the TArray<uint8_t> overload;
used by the x509 extension encoders, which build into a CBuffer instead.

- **`out`** --- The destination buffer; the encoded TLV is appended to whatever it already holds.
- **`innerContent`** --- The SEQUENCE's content octets.

**Returns:** true on success; false on failure.

### `static bool appendRaw(CBuffer& out, SReadOnlyByteSpan bytes)`

Appends bytes verbatim -- already the caller's own complete, independently-encoded TLV
(or concatenation of several) -- to out, with no further tag/length wrapping, unlike
appendTlv()/appendSequence(), which each build one new TLV around their content. Used
to splice a shared sub-structure (e.g. one AlgorithmIdentifier reused byte-for-byte in
two different places of the same document) into more than one destination.

- **`out`** --- The destination buffer; bytes is appended to whatever it already holds.
- **`bytes`** --- The already-encoded bytes to append.

**Returns:** true on success; false if out couldn't be grown.

### `static bool readBigInteger(TReadOnlySpan<uint8_t>& cursor, CBigNum& out)`

Reads one DER INTEGER element from cursor, advancing it past the element.

- **`cursor`** --- The remaining content to read from; advanced past the value read on success.
- **`out`** --- Receives the decoded value.

**Returns:** true if cursor started with a well-formed, non-negative INTEGER; false otherwise.

### `static bool readOuterSequence(SReadOnlyByteSpan der, TReadOnlySpan<uint8_t>& outContent)`

Reads a DER document's outer SEQUENCE tag-length-value, giving back its content octets.

- **`der`** --- The full DER-encoded document.
- **`outContent`** --- Receives the outer SEQUENCE's content octets.

**Returns:** true if der was a well-formed SEQUENCE; false otherwise.

### `static size_t maxIntegerSize(size_t contentBytes)`

- **`contentBytes`** --- The content length, in bytes, of a DER INTEGER TLV.

**Returns:** A safe upper bound on that TLV's total encoded size (tag + length + content).

### `static size_t maxSignatureSize(size_t orderByteLen)`

Safe upper bound for the size of `SEQUENCE {}` -- the
Dss-Sig-Value/Ecdsa-Sig-Value shape RFC 3279/SEC 1 define for DSA/ECDSA signatures --
where each of r/s is derived from a value up to orderByteLen bytes long (plus a
possible leading 0x00 pad, which the actual encoded signature frequently omits; this
is only the buffer size to allocate up front, not the exact signature length).

- **`orderByteLen`** --- The signing key's subgroup order, in bytes.

**Returns:** A safe upper bound on the DER-encoded signature's size.

## Example

Builds the `SEQUENCE { INTEGER r, INTEGER s }` that DSA/ECDSA signatures use, then reads it back. Every append*() appends to what the destination already holds rather than replacing it, which is how the inner members are concatenated before appendSequence() wraps them.

```cpp
// given: const CBigNum& r, const CBigNum& s
TArray<uint8_t> inner;
if (!CDer::appendBigInteger(inner, r) || !CDer::appendBigInteger(inner, s)) {
    return;
}

TArray<uint8_t> signature;
if (!CDer::appendSequence(signature, SReadOnlyByteSpan(inner.begin(), inner.size()))) {
    return;
}

SReadOnlyByteSpan content;
if (!CDer::readOuterSequence(SReadOnlyByteSpan(signature.begin(), signature.size()), content)) {
    return;
}

// readBigInteger() advances the cursor past the element it read, so the two calls take the
// members in order and an empty cursor afterwards means there was nothing trailing.
CBigNum readR, readS;
if (CDer::readBigInteger(content, readR) && CDer::readBigInteger(content, readS) && content.empty()) {
    // readR == r and readS == s
}
```

---

*Reference generated from [`certpp/asn1/der.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/asn1/der.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

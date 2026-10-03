# CWriter

`#include <certpp/asn1/writer.hpp>` --- `certpp::asn1`

Sequentially writes ASN.1 tag-length-values to an IStream, pairing CEncoder's
content-level encode*() methods with stream writing. The write-side counterpart to
CReader.

Every typed write*() method encodes its value's content into a scratch buffer via the
matching CEncoder::encode*(), then writes the full tag-length-value to the stream via
writeElement() (CEncoder::writeEncodedValue() under the hood), always under the plain
UNIVERSAL tag for that type. For an IMPLICIT-tagged or otherwise non-universal-tagged
value, encode the content with CEncoder directly and pass the custom CTag to
writeElement().

writeSequence()/writeSet() build a constructed value's content from already-encoded
children, exactly like CEncoder::writeSequenceOf()/writeSetOf() -- build each child (e.g.
with a nested CWriter over its own memory stream, or directly via CEncoder) before calling
either.

## Methods

### `explicit CWriter(IStreamPtr stream, EEncodingRule ruleSet = EAENC_DER)`

Constructs a CWriter that writes to the given stream.

- **`stream`** --- The stream to write to.
- **`ruleSet`** --- The ASN.1 encoding rule set to use.

### `bool writeElement(const CTag& tag, SReadOnlyByteSpan content)`

Writes a full tag-length-value to the stream from already-encoded content. The
low-level primitive every other write*() method builds on.

- **`tag`** --- The tag of the value to write.
- **`content`** --- The already-encoded content octets of the value.

**Returns:** True if the value was successfully encoded and written to the stream in full; otherwise, false.

### `bool writeSequence(TReadOnlySpan<SReadOnlyByteSpan> children)`

Writes a SEQUENCE from already-encoded children, exactly like
CEncoder::writeSequenceOf().

- **`children`** --- The already-encoded children, in encoding order.

**Returns:** True on success; otherwise, false.

### `bool writeSet(TSpan<SReadOnlyByteSpan> children)`

Writes a SET from already-encoded children, reordering them into CER/DER's canonical
ascending order first, exactly like CEncoder::writeSetOf().

- **`children`** --- The already-encoded children; reordered by this call.

**Returns:** True on success; otherwise, false.

### `bool writeBoolean(bool value)`

Writes a BOOLEAN.

- **`value`** --- The value to write.

**Returns:** True on success; otherwise, false.

### `bool writeInteger(int64_t value)`

Writes an INTEGER.

- **`value`** --- The value to write.

**Returns:** True on success; otherwise, false.

### `bool writeEnumerated(uint32_t value)`

Writes an ENUMERATED.

- **`value`** --- The value to write.

**Returns:** True on success; otherwise, false.

### `bool writeNull()`

Writes a NULL.

**Returns:** True on success; otherwise, false.

### `bool writeOctetString(SReadOnlyByteSpan value)`

Writes an OCTET STRING.

- **`value`** --- The octets to write.

**Returns:** True on success; otherwise, false.

### `bool writeOctetString(const COctet& value)`

Writes an OCTET STRING from an owning COctet.

- **`value`** --- The octets to write.

**Returns:** True on success; otherwise, false.

### `bool writeBitString(SReadOnlyByteSpan bits, uint8_t unusedBits)`

Writes a BIT STRING.

- **`bits`** --- The packed bit data octets.
- **`unusedBits`** --- The number of unused (padding) bits in the last octet of bits (0-7).

**Returns:** True on success; otherwise, false.

### `bool writeBitString(const COctet& bits, uint8_t unusedBits)`

Writes a BIT STRING from an owning COctet's packed bit data.

- **`bits`** --- The packed bit data octets.
- **`unusedBits`** --- The number of unused (padding) bits in the last octet of bits (0-7).

**Returns:** True on success; otherwise, false.

### `bool writeNamedBitList(SReadOnlyByteSpan bits, uint32_t bitCount)`

Writes a BIT STRING used as a NamedBitList (e.g. X.509's KeyUsage), trimming trailing
0 bits per X.690 11.2.2.

- **`bits`** --- The packed named bits, MSB-first (bit 0 is the MSB of bits[0]); must cover at least bitCount bits.
- **`bitCount`** --- The number of named bit positions in bits.

**Returns:** True on success; otherwise, false.

### `bool writeOid(TReadOnlySpan<uint32_t> arcs)`

Writes an OBJECT IDENTIFIER from its arc values.

- **`arcs`** --- The arc values (see CEncoder::encodedOidSize() for the constraints).

**Returns:** True on success; otherwise, false.

### `template<typename TChar> bool writeOidString(const TString<TChar>& text)`

Writes an OBJECT IDENTIFIER from its dotted-decimal text form (e.g.
"1.2.840.113549.1.1.1"); see CEncoder::encodeOidString().
@tparam TChar The source TString's character type (char or wchar_t).

- **`text`** --- The dotted-decimal OID text to write.

**Returns:** True on success; otherwise, false.

### `bool writeText(EUniversalTags kind, SReadOnlyByteSpan text)`

Writes a character string type's content; see CEncoder::encodeText() for which kinds
get their character set validated.

- **`kind`** --- The universal string tag to write.
- **`text`** --- The text to write.

**Returns:** True on success; otherwise, false.

### `template<typename TChar> bool writeString(EUniversalTags kind, const TString<TChar>& text)`

Writes a character string type's content directly from a TString; see
CEncoder::encodeString().
@tparam TChar The source TString's character type (char or wchar_t).

- **`kind`** --- The universal string tag to write.
- **`text`** --- The text to write.

**Returns:** True on success; otherwise, false.

### `bool writeUtcTime(const SDateTime& time)`

Writes a UTCTime.

- **`time`** --- The time to write; see CEncoder::encodeUtcTime() for the constraints.

**Returns:** True on success; otherwise, false.

### `bool writeGeneralizedTime(const SDateTime& time)`

Writes a GeneralizedTime.

- **`time`** --- The time to write; see CEncoder::encodeGeneralizedTime() for the constraints.

**Returns:** True on success; otherwise, false.

### `bool writeDistinguishedName(const CDistinguishedName& value)`

Writes a CDistinguishedName; see CEncoder::encodeDistinguishedName() for the exact
structure written.

- **`value`** --- The distinguished name to write.

**Returns:** True on success; otherwise, false.

## Example

Writes a few typed elements, then a SEQUENCE and a SET built from children that are already complete tag-length-values -- writeSequence()/writeSet() wrap, they do not encode. writeSet() also reorders its argument in place into DER's canonical order, so that array is not left as-is.

```cpp
// given: const IStreamPtr& out, SReadOnlyByteSpan firstChild, SReadOnlyByteSpan secondChild
CWriter writer(out, EAENC_DER);

if (!writer.writeInteger(1) || !writer.writeNull()) {
    return;
}

SReadOnlyByteSpan children[] = { firstChild, secondChild };
if (!writer.writeSequence(TReadOnlySpan<SReadOnlyByteSpan>(children, 2))) {
    return;
}

if (!writer.writeSet(TSpan<SReadOnlyByteSpan>(children, 2))) {
    return;
}
```

---

*Reference generated from [`certpp/asn1/writer.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/asn1/writer.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

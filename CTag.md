# CTag

`#include <certpp/asn1/tag.hpp>` --- `certpp::asn1`

Represents an ASN.1 tag.

## Constants

- `static constexpr Shortcut EOC =`
- `static constexpr Shortcut BOOLEAN =`
- `static constexpr Shortcut INTEGER =`
- `static constexpr Shortcut STRING_BIT =`
- `static constexpr Shortcut CONSTRUCTED_STRING_BIT =`
- `static constexpr Shortcut STRING_OCTET =`
- `static constexpr Shortcut CONSTRUCTED_STRING_OCTET =`
- `static constexpr Shortcut NULL_ =`
- `static constexpr Shortcut OBJ_ID =`
- `static constexpr Shortcut ENUMERATED =`
- `static constexpr Shortcut SEQ =`
- `static constexpr Shortcut SET_OF =`
- `static constexpr Shortcut TIME_UTC_ =`
- `static constexpr Shortcut TIME_GENERAL =`

## Fields

- `struct Shortcut`

## Methods

### `CTag()`

Constructs an invalid ASN.1 tag.

### `CTag(const Shortcut& shortcut)`

Constructs an ASN.1 tag from a shortcut structure.

- **`shortcut`** --- The shortcut structure containing the flags and value.

### `CTag(EUniversalTags tag, bool constructed = false)`

Constructs an ASN.1 tag with the specified universal tag and constructed flag.

- **`tag`** --- The universal tag.
- **`constructed`** --- True if the tag is constructed, false otherwise.

### `CTag(ETagClass tagClass, uint32_t value, bool constructed = false)`

Constructs an ASN.1 tag with the specified tag class, value, and constructed flag.

- **`tagClass`** --- The class of the ASN.1 tag.
- **`value`** --- The value of the ASN.1 tag.
- **`constructed`** --- True if the tag is constructed, false otherwise.

### `CTag(const CTag& other)`

Constructs a copy of the given ASN.1 tag.

- **`other`** --- The ASN.1 tag to copy.

### `CTag(CTag&& other) noexcept`

Constructs an ASN.1 tag by moving the contents of another ASN.1 tag.

- **`other`** --- The ASN.1 tag to move.

### `inline CTag& operator=(const CTag& other)`

Assigns the contents of another ASN.1 tag to this tag.

- **`other`** --- The ASN.1 tag to assign from.

**Returns:** A reference to this ASN.1 tag.

### `inline CTag& operator=(CTag&& other) noexcept`

Assigns the contents of another ASN.1 tag to this tag using move semantics.

- **`other`** --- The ASN.1 tag to move from.

**Returns:** A reference to this ASN.1 tag.

### `inline bool isValid() const`

Checks if the ASN.1 tag is valid.

**Returns:** True if the tag is valid, false otherwise.

### `inline operator bool() const`

Checks if the ASN.1 tag is valid.

**Returns:** True if the tag is valid, false otherwise.

### `inline bool operator!() const`

Checks if the ASN.1 tag is not valid.

**Returns:** True if the tag is not valid, false otherwise.

### `inline ETagClass tagClass() const`

Returns the class of the ASN.1 tag.

### `inline bool isConstructed() const`

Returns true if the ASN.1 tag is constructed.

### `inline uint32_t value() const`

Returns the value of the ASN.1 tag.

### `inline CTag asConstructed() const`

Returns a copy of the ASN.1 tag marked as constructed.

### `inline CTag asPrimitive() const`

Returns a copy of the ASN.1 tag marked as primitive.

### `static CTag decode(TReadOnlySpan<uint8_t> source, size_t& bytesRead)`

Tries to decode an ASN.1 tag from the given source span.

- **`source`** --- The source span containing the encoded ASN.1 tag.
- **`bytesRead`** --- The number of bytes read from the source span.

**Returns:** The decoded ASN.1 tag.

### `inline size_t encodedSize() const`

Returns the size of the encoded ASN.1 tag.

### `bool encode(TSpan<uint8_t> destination, size_t& bytesWritten) const`

Encodes the ASN.1 tag into the given destination span.

- **`destination`** --- The destination span to write the encoded ASN.1 tag.
- **`bytesWritten`** --- The number of bytes written to the destination span.

**Returns:** True if the encoding was successful, false otherwise.

### `inline bool equals(const CTag& other) const`

Checks if this ASN.1 tag is equal to another ASN.1 tag.

- **`other`** --- The other ASN.1 tag to compare with.

**Returns:** True if the tags are equal, false otherwise.

### `inline bool operator==(const CTag& other) const`

Checks if this ASN.1 tag is equal to another ASN.1 tag using the equality operator.

- **`other`** --- The other ASN.1 tag to compare with.

**Returns:** True if the tags are equal, false otherwise.

### `inline bool operator!=(const CTag& other) const`

Checks if this ASN.1 tag is not equal to another ASN.1 tag using the inequality operator.

- **`other`** --- The other ASN.1 tag to compare with.

**Returns:** True if the tags are not equal, false otherwise.

### `inline bool hasSameClass(const CTag& other) const`

Checks if this ASN.1 tag has the same class as another ASN.1 tag.

- **`other`** --- The other ASN.1 tag to compare with.

**Returns:** True if the tags have the same class, false otherwise.

### `inline bool hasSameValue(const CTag& other) const`

Checks if this ASN.1 tag has the same value as another ASN.1 tag.

- **`other`** --- The other ASN.1 tag to compare with.

**Returns:** True if the tags have the same value, false otherwise.

### `inline bool hasSameClassAndValue(const CTag& other) const`

Checks if this ASN.1 tag has the same class and value as another ASN.1 tag.

- **`other`** --- The other ASN.1 tag to compare with.

**Returns:** True if the tags have the same class and value, false otherwise.

## Nested types

- `struct CTag::Shortcut`

## Example

Decodes the tag at the front of an encoded element and re-encodes it. Compare whole tags, not just value(): equals() takes the class and the constructed bit into account and deliberately ignores the raw low bits decode() keeps, so a decoded SEQUENCE tag does compare equal here.

```cpp
// given: SReadOnlyByteSpan element
size_t bytesRead = 0;
CTag tag = CTag::decode(element, bytesRead);

if (!tag) {
    return;
}

if (tag == CTag(CTag::SEQ)) {
    // universal, constructed, number 16
}

uint8_t buf[6];
size_t written = 0;

if (!tag.encode(TSpan<uint8_t>(buf, sizeof(buf)), written)) {
    return;
}

if (written != bytesRead || std::memcmp(buf, element.data, written) != 0) {
    return;     // only reachable on a non-minimal (BER) tag encoding
}
```

---

*Reference generated from [`certpp/asn1/tag.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/asn1/tag.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# CName

`#include <certpp/name.hpp>` --- `certpp`

Represents a name component of a distinguished name (DN) in a certificate.
This only can take `ASCII` characters. Non-ASCII characters are escaped.

## Constants

- `static constexpr size_t MAX_LEN = 256` --- The maximum length of a name component.
- `static constexpr size_t MAX_OID_ARCS = 10` --- The maximum number of arcs any recognized DN attribute-type OBJECT IDENTIFIER has -- the size an attributeOid() caller's output span has to be able to take. The X.520 attributeType arc needs only 4 ({}); RFC 4519's domainComponent (0.9.2342.19200300.100.1.25) needs all 10.

## Methods

### `CName()`

Default constructor for the CName class.
Initializes the name type to ENAME_NONE and sets the data pointer to nullptr.

### `CName(ENameType type, const char* str, size_t limit = size_t(-1))`

Constructs a CName with the specified type and string data. Non-ASCII bytes (> 127)
are escaped with a leading backslash -- see reset() for the exact rules.

If str is null, limit is zero, or the string is empty (up to limit, or up to its own
NUL if that comes first), the result is an empty CName (type() == ENAME_NONE, same as
the default constructor), rather than reporting failure.

- **`type`** --- The type of the name component.
- **`str`** --- The string data for the name component.
- **`limit`** --- The maximum number of characters to consider from str; a NUL within limit ends the string early, same as reset().

### `CName(const CName& other)`

Copy constructor for the CName class.

- **`other`** --- The other CName object to copy from.

### `CName(CName&& other) noexcept`

Move constructor for the CName class.

- **`other`** --- The other CName object to move from.

### `~CName()`

Destructor for the CName class.
Frees the allocated memory for the name data.

### `inline CName& operator=(const CName& other)`

Copy assignment operator for the CName class.

- **`other`** --- The other CName object to copy from.

**Returns:** A reference to the current CName object.

### `inline CName& operator=(CName&& other) noexcept`

Move assignment operator for the CName class.

- **`other`** --- The other CName object to move from.

**Returns:** A reference to the current CName object.

### `inline bool empty() const`

Checks if the name component is empty (i.e., has a type of ENAME_NONE).

**Returns:** true if the name component is empty, false otherwise.

### `inline operator bool() const`

Checks if the name component is not empty.

**Returns:** true if the name component is not empty, false otherwise.

### `inline bool operator !() const`

Checks if the name component is empty (i.e., has a type of ENAME_NONE).

**Returns:** true if the name component is empty, false otherwise.

### `inline ENameType type() const`

Retrieves the type of the name component.

**Returns:** The type of the name component.

### `inline SDjbValue hash() const`

Retrieves the precomputed DJB hash value of the name component.

**Returns:** The DJB hash value of the name component.

### `static ENameType typeOf(const char* key)`

Retrieves the name component type corresponding to a given key.

- **`key`** --- The key representing the name component.

**Returns:** The type of the name component corresponding to the specified key.

### `static inline const char* keyOf(ENameType type)`

Retrieves the key corresponding to a given name component type.

- **`type`** --- The type of the name component.

**Returns:** The key corresponding to the specified type.

### `static inline const char* labelOf(ENameType type)`

Retrieves the label corresponding to a given name component type.

- **`type`** --- The type of the name component.

**Returns:** The label corresponding to the specified type.

### `static bool attributeOid(ENameType type, TSpan<uint32_t> outArcs, size_t& outArcCount)`

Retrieves the DN attribute-type OBJECT IDENTIFIER arcs corresponding to a given name
component type (e.g. ENAME_CN -> {}). Used by the asn1 module to encode a
CDistinguishedName's components as AttributeTypeAndValue.type.

- **`type`** --- The name component type.
- **`outArcs`** --- The destination for the OID's arc values; a span of MAX_OID_ARCS takes any recognized type, and a shorter one only the types whose OID fits it.
- **`outArcCount`** --- The number of arcs written to outArcs -- 4 for every X.520 type, 10 for ENAME_DC.

**Returns:** true if type is a recognized, non-ENAME_NONE type and outArcs had enough room; otherwise, false.

### `static ENameType attributeTypeOf(TReadOnlySpan<uint32_t> arcs)`

Retrieves the name component type corresponding to a given DN attribute-type OBJECT
IDENTIFIER's arc values, the inverse of attributeOid(). Used by the asn1 module to
decode a CDistinguishedName's components from AttributeTypeAndValue.type.

- **`arcs`** --- The OID's arc values.

**Returns:** The corresponding name component type, or ENAME_NONE if arcs isn't a recognized DN attribute OID.

### `inline const char* key() const`

Retrieves the key corresponding to the name component's type.

**Returns:** The key corresponding to the name component's type.

### `inline const char* label() const`

Retrieves the label corresponding to the name component's type.

**Returns:** The label corresponding to the name component's type.

### `inline size_t size() const`

Retrieves the size (length) of the name component's data.

**Returns:** The size of the name component's data.

### `inline TReadOnlySpan<char> toSpan() const`

Converts the name component to a read-only span of characters.

**Returns:** A read-only span representing the name component's data.

### `int32_t compare(const CName& other) const`

Compares the current name component with another name component.

- **`other`** --- The other name component to compare with.

**Returns:** A negative value if the current component is less than the other, zero if they are equal, and a positive value if the current component is greater.

### `bool equals(const CName& other) const`

Compares the current name component with another name component for equality.
This internally uses the `DJB` hash for quick comparison based on the precomputed hash values.
And, if the hashes match, it performs a full memory comparison to ensure equality.

- **`other`** --- The other name component to compare with.

**Returns:** true if the name components are equal, false otherwise.

### `inline bool operator==(const CName& other) const`

Checks if the current name component is equal to another name component.

- **`other`** --- The other name component to compare with.

**Returns:** true if the name components are equal, false otherwise.

### `inline bool operator!=(const CName& other) const`

Checks if the current name component is not equal to another name component.

- **`other`** --- The other name component to compare with.

**Returns:** true if the name components are not equal, false otherwise.

### `void toString(CString& out, bool escaped = false) const`

Converts the name component to a string representation.

**Returns:** A string representing the name component's data.

### `void toString(CWideString& out, bool escaped = false) const`

Converts the name component to a wide string representation.

- **`out`** --- The output wide string to store the name component's data.
- **`escaped`** --- Whether to include escaped non-ASCII characters.

### `template<typename U> inline TString<U> toString(bool escaped = false) const`

Converts the name component to a string representation of a different character type.

@tparam U The character type of the resulting string.

- **`escaped`** --- Whether to include escaped non-ASCII characters.

**Returns:** A TString of the specified character type representing the name component's data.

## Nested types

- `struct CName::SAttributeOid` --- One recognized DN attribute type's OBJECT IDENTIFIER, as its arc values plus how many of them are in use -- a plain fixed-size array can't hold the table, since domainComponent's OID is 10 arcs long where every X.520 one is 4.

## Example

Builds one DN attribute and renders it. A CName stores non-ASCII bytes escaped internally; toString(out, false) undoes that and gives the original bytes back, while toString(out, true) shows the stored form -- so the default is what you want for display.

```cpp
// given: const CString& value
CName cn(ENAME_CN, value.toPtr(), value.size());
if (!cn) {
    return;   // a null or empty input yields an empty CName, not a reported failure
}

CString plain;
cn.toString(plain, false);

// equals() short-circuits on the precomputed DJB hash before comparing bytes, so it is the
// cheap comparison; compare() is the ordering one.
CName other(ENAME_CN, "example.com");
if (cn.equals(other)) {
    // same type and same value
}

if (CName::typeOf(CName::keyOf(cn.type())) != cn.type()) {
    return;   // key <-> type is a round trip for every recognized attribute
}
```

---

*Reference generated from [`certpp/name.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/name.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

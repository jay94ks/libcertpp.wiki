# CDistinguishedName

`#include <certpp/name.hpp>` --- `certpp`

Represents a distinguished name, which is a sequence of name components.

## Methods

### `CDistinguishedName()`

Constructs an empty distinguished name.

### `CDistinguishedName(const CDistinguishedName& other)`

Copy constructor for the distinguished name.

- **`other`** --- The distinguished name to copy from.

### `CDistinguishedName(CDistinguishedName&& other) noexcept`

Move constructor for the distinguished name.

- **`other`** --- The distinguished name to move from.

### `inline CDistinguishedName& operator=(const CDistinguishedName& other)`

Copy assignment operator for the distinguished name.

- **`other`** --- The distinguished name to copy from.

**Returns:** A reference to the current distinguished name.

### `inline CDistinguishedName& operator=(CDistinguishedName&& other) noexcept`

Move assignment operator for the distinguished name.

- **`other`** --- The distinguished name to move from.

**Returns:** A reference to the current distinguished name.

### `static bool tryParse(CDistinguishedName& out, const CString& s)`

Attempts to parse a distinguished name from a string.

- **`out`** --- The distinguished name object to populate.
- **`s`** --- The input string containing the distinguished name.

**Returns:** true if parsing was successful, false otherwise.

### `static bool tryParse(CDistinguishedName& out, const CWideString& s)`

Attempts to parse a distinguished name from a wide string.

- **`out`** --- The distinguished name object to populate.
- **`s`** --- The input wide string containing the distinguished name.

**Returns:** true if parsing was successful, false otherwise.

### `inline bool empty() const`

Checks if the distinguished name is empty.

**Returns:** true if the distinguished name has no components, false otherwise.

### `inline operator bool() const`

Checks if the distinguished name is not empty.

**Returns:** true if the distinguished name has at least one component, false otherwise.

### `inline bool operator !() const`

Checks if the distinguished name is empty.

**Returns:** true if the distinguished name has no components, false otherwise.

### `inline size_t size() const`

Retrieves the number of name components in the distinguished name.

**Returns:** The number of name components.

### `inline void keys(TArray<ENameType>& c) const`

Retrieves the keys (name component types) of the distinguished name.

- **`c`** --- The array to store the keys.

### `inline bool has(ENameType type) const`

Checks if the distinguished name contains a name component of the specified type.

- **`type`** --- The type of the name component to check.

**Returns:** true if the name component exists, false otherwise.

### `bool trySet(const CName& value, bool overwrite = false)`

Attempts to set the name component for the specified type.

- **`value`** --- The value of the name component to set.
- **`overwrite`** --- Indicates whether to overwrite the existing name component if it already exists.

**Returns:** true if the name component is set successfully, false otherwise.

### `bool tryGet(ENameType type, CName& out) const`

Attempts to retrieve the name component corresponding to the specified type.

- **`type`** --- The type of the name component to retrieve.
- **`out`** --- The output parameter to store the retrieved name component.

**Returns:** true if the name component exists and is retrieved successfully, false otherwise.

### `int32_t compare(const CDistinguishedName& other) const`

Compares the current distinguished name with another distinguished name.

- **`other`** --- The other distinguished name to compare with.

**Returns:** A negative value if the current distinguished name is less than the other, zero if they are equal, and a positive value if the current distinguished name is greater than the other.

### `inline bool operator==(const CDistinguishedName& other) const`

Checks if the current distinguished name is equal to another distinguished name.

- **`other`** --- The other distinguished name to compare with.

**Returns:** true if the distinguished names are equal, false otherwise.

### `inline bool operator!=(const CDistinguishedName& other) const`

Checks if the current distinguished name is not equal to another distinguished name.

- **`other`** --- The other distinguished name to compare with.

**Returns:** true if the distinguished names are not equal, false otherwise.

### `void toString(CString& out, bool escaped = false) const`

Converts the distinguished name to a string representation.

- **`out`** --- The output parameter to store the string representation of the distinguished name.
- **`escaped`** --- Indicates whether to escape special characters in the string representation.

### `void toString(CWideString& out, bool escaped = false) const`

Converts the distinguished name to a wide string representation.

- **`out`** --- The output parameter to store the wide string representation of the distinguished name.
- **`escaped`** --- Indicates whether to escape special characters in the wide string representation.

### `template<typename U> inline TString<U> toString(bool escaped = false) const`

Converts the distinguished name to a string representation of a different character type.

@tparam U The character type of the resulting string.

- **`escaped`** --- Indicates whether to escape special characters in the string representation.

**Returns:** A TString of the specified character type representing the distinguished name.

## Example

Parses a "CN=..., O=..., C=..." distinguished name and reads one component back. tryParse() fails outright on an attribute type it does not recognize rather than dropping it: a dropped attribute would make two genuinely different names compare equal, and DN equality is what matches an issuer to a subject.

```cpp
// given: const CString& text
CDistinguishedName dn;
if (!CDistinguishedName::tryParse(dn, text)) {
    return;
}

CName cn;
if (!dn.tryGet(ENAME_CN, cn)) {
    return;
}

// trySet() refuses to replace a component that is already present unless told to overwrite,
// so the second argument is not optional once the name came from somewhere else.
if (!dn.trySet(CName(ENAME_O, "Example Corp"), true)) {
    return;
}

CString rendered;
dn.toString(rendered);
```

---

*Reference generated from [`certpp/name.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/name.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

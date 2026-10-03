# COctet

`#include <certpp/io/octet.hpp>` --- `certpp`

Represents octets (8-bit byte) in the certpp library.
This is not designed to build dynamically resizable arrays of octets.
Commonly, this class is used to represent fixed-size octets.

## Methods

### `COctet()`

Default constructor.
Initializes an empty COctet instance.

### `COctet(const uint8_t* data, size_t size)`

Constructs a COctet instance with the given data.

- **`data`** --- Pointer to the data to store.
- **`size`** --- Size of the data to store.

### `COctet(const SReadOnlyByteSpan& span)`

Constructs a COctet instance from a read-only byte span.

- **`span`** --- The read-only byte span to store.

### `COctet(const COctet& other)`

Copy constructor.

- **`other`** --- The COctet instance to copy from.

### `COctet(COctet&& other) noexcept`

Move constructor.

- **`other`** --- The COctet instance to move from.

### `~COctet()`

Destructor.
Releases the allocated memory for the octet.

### `inline COctet& operator=(const COctet& other)`

Copy assignment operator.

- **`other`** --- The COctet instance to copy from.

**Returns:** Reference to this instance.

### `inline COctet& operator=(COctet&& other) noexcept`

Move assignment operator.

- **`other`** --- The COctet instance to move from.

**Returns:** Reference to this instance.

### `inline operator bool() const`

Checks if the octet is not empty.

**Returns:** True if the octet is not empty, false otherwise.

### `inline bool operator!() const`

Checks if the octet is empty using the logical NOT operator.

**Returns:** True if the octet is empty, false otherwise.

### `inline bool empty() const`

Checks if the octet is empty.

**Returns:** True if the octet is empty, false otherwise.

### `inline size_t size() const`

Retrieves the size of the octet.

**Returns:** The size of the octet.

### `inline const uint8_t* toPtr() const`

Retrieves a pointer to the data stored in the octet.

**Returns:** Pointer to the data.

### `inline SReadOnlyByteSpan toSpan() const`

Retrieves a read-only byte span representing the octet's data.

**Returns:** The read-only byte span.

### `bool store(const uint8_t* data, size_t size)`

Stores the given data into the octet.

- **`data`** --- Pointer to the data to store.
- **`size`** --- Size of the data to store.

**Returns:** True if the data was successfully stored, false otherwise.

### `inline bool store(const SReadOnlyByteSpan& span)`

Stores the given read-only byte span into the octet.

- **`span`** --- The read-only byte span to store.

**Returns:** True if the data was successfully stored, false otherwise.

### `void clear()`

Clears the octet, releasing any allocated memory and resetting its size to zero.

### `void secureClear()`

Zeroizes the stored bytes, then clears as clear() does.

This exists because the bytes a COctet owns are reachable only through the read-only
toPtr()/toSpan(), so a caller holding secret material in one -- a PKCS#9
`challengePassword`, a decoded private key blob -- cannot wipe it with
CSecure::zero() without a const_cast. Opening a mutable pointer instead would let
anything rewrite an owned buffer piecemeal, which is the one thing store()'s
replace-the-whole-content design is meant to prevent; naming the operation keeps the
capability to the single use that needs it.

The limitation is the same one CBigNum::secureClear() documents, and it is worth
stating rather than implying: this reaches the bytes *this* instance owns, at the
moment it is called. It does not reach a copy some earlier assignment made, nor the
block store() frees when it replaces content with a different size, nor whatever a
caller's own buffer still holds. It shortens the window a secret stays in freed
memory; it does not close it.

## Example

Takes a private copy of a blob that only lives as long as the caller's span. store() reports false for a null or zero-length source and leaves whatever the octet already held, so an empty input has to go through clear() instead of store().

```cpp
// given: SReadOnlyByteSpan der
COctet owned;
if (der.empty()) {
    owned.clear();
} else if (!owned.store(der)) {
    return;
}

if (!owned) {
    return;
}

// toSpan()/toPtr() are views into the octet's own allocation, valid only while it lives.
SReadOnlyByteSpan view = owned.toSpan();
if (view.size > 1 && view[0] == 0x30) {
    // a SEQUENCE tag: this looks like DER
}

// If what it held were secret -- a decoded private key, a challengePassword -- release it
// with secureClear() rather than clear(). The octet's bytes are reachable only through the
// read-only toPtr()/toSpan(), so CSecure::zero() cannot be pointed at them from outside;
// secureClear() is that operation, named rather than reached through a const_cast.
owned.secureClear();
```

---

*Reference generated from [`certpp/io/octet.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/io/octet.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

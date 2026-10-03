# TReadOnlySpan<...>

`#include <certpp/io/span.hpp>` --- `certpp`

Template: `template <typename T>`

Represents a read-only span of memory.

## Fields

- `const T* data`
- `size_t size`

## Methods

### `constexpr TReadOnlySpan(const T* data = nullptr, size_t size = 0) noexcept`

Constructs a span with the given data pointer and size.

- **`data`** --- Pointer to the beginning of the memory span.
- **`size`** --- Size of the memory span in bytes.

### `constexpr TReadOnlySpan(const TSpan<T>& other) noexcept`

Constructs a read-only span from a regular span.

- **`other`** --- The regular span to construct from.

### `constexpr bool empty() const noexcept`

Checks if the span is empty.

**Returns:** True if the span has no data or size is zero, false otherwise.

### `constexpr operator bool() const noexcept`

Checks if the span is not empty.

**Returns:** True if the span has data and size is non-zero, false otherwise.

### `constexpr bool operator!() const noexcept`

Checks if the span is empty.

**Returns:** True if the span has no data or size is zero, false otherwise.

### `constexpr bool operator==(const TReadOnlySpan<T>& other) const noexcept`

Checks if two spans are equal.

- **`other`** --- The other span to compare with.

**Returns:** True if both spans have the same data pointer and size, false otherwise.

### `constexpr bool operator!=(const TReadOnlySpan<T>& other) const noexcept`

Checks if two spans are not equal.

- **`other`** --- The other span to compare with.

**Returns:** True if the spans have different data pointers or sizes, false otherwise.

### `constexpr const T* begin() const noexcept`

Returns a pointer to the beginning of the memory span.

**Returns:** Pointer to the beginning of the memory span.

### `constexpr const T* end() const noexcept`

Returns a pointer to the end of the memory span.

**Returns:** Pointer to the end of the memory span.

### `constexpr const T& operator[](size_t index) const noexcept`

Accesses the element at the specified index (const version).

- **`index`** --- The index of the element to access.

**Returns:** Const reference to the element at the specified index.

### `constexpr TReadOnlySpan<T> slice(size_t offset, size_t length) const noexcept`

Returns a subspan of the memory span starting at the given offset with the specified length.

- **`offset`** --- Offset from the beginning of the memory span.
- **`length`** --- Length of the subspan.

**Returns:** A new TSpan representing the subspan.

### `constexpr TReadOnlySpan<T> slice(size_t offset) const noexcept`

Returns a subspan of the memory span starting at the given offset.

- **`offset`** --- Offset from the beginning of the memory span.

**Returns:** A new TSpan representing the subspan.

### `template<typename U> constexpr TReadOnlySpan<U> reinterpret() const noexcept`

Reinterprets the memory span as a span of a different type.

@tparam U The type to reinterpret the memory span as.

**Returns:** A new TSpan representing the reinterpreted memory span.

### `inline int32_t compare(const TReadOnlySpan<T>& other) const`

Compares this span with another span.

- **`other`** --- The other span to compare with.

**Returns:** A negative value if this span is less than the other span, zero if they are equal, and a positive value if this span is greater than the other span.

### `inline bool sequencialEqual(const TReadOnlySpan<T>& other) const noexcept`

Checks if this span is sequentially equal to another span.

- **`other`** --- The other span to compare with.

**Returns:** True if the spans are sequentially equal, false otherwise.

### `inline size_t copyTo(TSpan<T>& destination) const noexcept`

Copies the contents of this span to the destination span.

- **`destination`** --- The destination span to copy to.

**Returns:** The number of elements copied.

## Example

SReadOnlyByteSpan is the alias a caller names for an immutable, non-owning view. Its operator== compares the pointer and the size, not the bytes -- comparing contents is sequencialEqual(), and for anything secret it is CSecure::equals().

```cpp
// given: SReadOnlyByteSpan first, SReadOnlyByteSpan second
if (first.empty() || second.empty()) {
    return;
}

if (first == second) {
    // the very same buffer, not merely equal bytes
}

if (first.sequencialEqual(second)) {
    // equal contents, wherever they live
}

// slice() clamps to what is there instead of running off the end, so an over-long length or
// an offset past the end yields a shorter or empty span rather than a wild read.
SReadOnlyByteSpan body = first.slice(2);
if (body.size >= 4 && body.slice(0, 4).sequencialEqual(second.slice(0, 4))) {
    // the two share a 4-byte prefix after the first's first two bytes
}
```

---

*Reference generated from [`certpp/io/span.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/io/span.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

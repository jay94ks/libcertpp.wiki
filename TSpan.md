# TSpan<...>

`#include <certpp/io/span.hpp>` --- `certpp`

Template: `template <typename T>`

Represents a span of contiguous memory.
Typically used to refer to a sequence of bytes without owning the underlying storage.

## Fields

- `T* data`
- `size_t size` --- Number of elements in the span.

## Methods

### `constexpr TSpan(T* data = nullptr, size_t size = 0) noexcept`

Constructs a span with the given data pointer and size.

- **`data`** --- Pointer to the beginning of the memory span.
- **`size`** --- Size of the memory span in bytes.

### `constexpr bool empty() const noexcept`

Checks if the span is empty.

**Returns:** True if the span has no data or size is zero, false otherwise.

### `constexpr operator bool() const noexcept`

Checks if the span is not empty.

**Returns:** True if the span has data and size is non-zero, false otherwise.

### `constexpr bool operator!() const noexcept`

Checks if the span is empty.

**Returns:** True if the span has no data or size is zero, false otherwise.

### `constexpr bool operator==(const TSpan<T>& other) const noexcept`

Checks if two spans are equal.

- **`other`** --- The other span to compare with.

**Returns:** True if both spans have the same data pointer and size, false otherwise.

### `constexpr bool operator!=(const TSpan<T>& other) const noexcept`

Checks if two spans are not equal.

- **`other`** --- The other span to compare with.

**Returns:** True if the spans have different data pointers or sizes, false otherwise.

### `constexpr T* begin() const noexcept`

Returns a pointer to the beginning of the memory span.

**Returns:** Pointer to the beginning of the memory span.

### `constexpr T* end() const noexcept`

Returns a pointer to the end of the memory span.

**Returns:** Pointer to the end of the memory span.

### `constexpr T& operator[](size_t index) noexcept`

Accesses the element at the specified index.

- **`index`** --- The index of the element to access.

**Returns:** Reference to the element at the specified index.

### `constexpr const T& operator[](size_t index) const noexcept`

Accesses the element at the specified index (const version).

- **`index`** --- The index of the element to access.

**Returns:** Const reference to the element at the specified index.

### `constexpr TSpan<T> slice(size_t offset, size_t length) const noexcept`

Returns a subspan of the memory span starting at the given offset with the specified length.

- **`offset`** --- Offset from the beginning of the memory span.
- **`length`** --- Length of the subspan.

**Returns:** A new TSpan representing the subspan.

### `constexpr TSpan<T> slice(size_t offset) const noexcept`

Returns a subspan of the memory span starting at the given offset.

- **`offset`** --- Offset from the beginning of the memory span.

**Returns:** A new TSpan representing the subspan.

### `template<typename U> constexpr TSpan<U> reinterpret() const noexcept`

Reinterprets the memory span as a span of a different type.

@tparam U The type to reinterpret the memory span as.

**Returns:** A new TSpan representing the reinterpreted memory span.

### `inline int32_t compare(const TSpan<T>& other) const`

Compares this span with another span.

- **`other`** --- The other span to compare with.

**Returns:** A negative value if this span is less than the other span, zero if they are equal, and a positive value if this span is greater than the other span.

### `inline bool sequencialEqual(const TSpan<T>& other) const noexcept`

Checks if this span is sequentially equal to another span.

- **`other`** --- The other span to compare with.

**Returns:** True if the spans are sequentially equal, false otherwise.

### `inline size_t copyTo(TSpan<T>& destination) const noexcept`

Copies the contents of this span to the destination span.

- **`destination`** --- The destination span to copy to.

**Returns:** The number of elements copied.

### `inline void fill(const T& value) noexcept`

Fills the span with the specified value.

- **`value`** --- The value to fill every element with.

### `inline void clear() noexcept`

Clears the span by setting all elements to zero.

## Example

SByteSpan is the mutable alias a caller names, and it carries capacity, not length: the span over a 64-byte buffer keeps reporting 64 until something narrows it. Track what was written and slice() down to that.

```cpp
// given: SReadOnlyByteSpan source
uint8_t buf[64];
SByteSpan out(buf, sizeof(buf));
out.clear();

const size_t written = source.copyTo(out);
if (written == 0) {
    return;
}

// out.size is still 64 -- copyTo() reports a length, it does not narrow the span. Pass the
// narrowed span onward, not `out`, or everything downstream reads the padding too.
SByteSpan used = out.slice(0, written);
const SDjbValue tag = CDjb::compute(used);
if (tag == 0) {
    return;
}

CSecure::zero(out);   // the whole buffer, padding included
```

---

*Reference generated from [`certpp/io/span.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/io/span.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

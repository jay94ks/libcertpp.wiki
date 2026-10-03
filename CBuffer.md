# CBuffer

`#include <certpp/io/buffer.hpp>` --- `certpp`

Represents a buffer for storing binary data.
This is designed to build dynamically resizable buffers.
Commonly, this class is used for managing dynamic binary data in memory.

## Methods

### `CBuffer()`

Default constructor initializes an empty buffer.

### `CBuffer(const uint8_t* data, size_t size)`

Constructs a buffer and stores the given data.

- **`data`** --- A pointer to the data to be stored.
- **`size`** --- The size of the data to be stored.

### `CBuffer(size_t size)`

Constructs a buffer with the specified size.

- **`size`** --- The size of the buffer to be created.

### `CBuffer(const CBuffer& other)`

Copy constructor creates a buffer by copying the data from another buffer.

- **`other`** --- The buffer to be copied.

### `CBuffer(CBuffer&& other) noexcept`

Move constructor transfers ownership of the data from another buffer.

- **`other`** --- The buffer to be moved.

### `~CBuffer()`

Destructor releases the allocated memory.

### `inline CBuffer& operator=(const CBuffer& other)`

Copy assignment operator.

- **`other`** --- The buffer to be copied.

**Returns:** A reference to this buffer.

### `inline CBuffer& operator=(CBuffer&& other) noexcept`

Move assignment operator.

- **`other`** --- The buffer to be moved.

**Returns:** A reference to this buffer.

### `inline operator bool() const`

Checks if the buffer is not empty.

**Returns:** True if the buffer is not empty, false otherwise.

### `inline bool operator!() const`

Checks if the buffer is empty using the logical NOT operator.

**Returns:** True if the buffer is empty, false otherwise.

### `inline bool empty() const`

Checks if the buffer is empty.

**Returns:** True if the buffer is empty, false otherwise.

### `inline size_t size() const`

Retrieves the size of the buffer.

**Returns:** The size of the buffer.

### `inline void clear()`

Clears the buffer by resizing it to zero.

### `bool resize(size_t size)`

Resizes the buffer to the specified size.

- **`size`** --- The new size of the buffer.

**Returns:** True if the buffer was successfully resized, false otherwise.

### `inline uint8_t* toPtr() const`

Retrieves a pointer to the buffer's data.

**Returns:** A pointer to the buffer's data, or nullptr if the buffer is empty.

### `inline SByteSpan toSpan() const`

Retrieves a span representing the buffer's data.

**Returns:** A span representing the buffer's data.

### `inline uint8_t& operator[](size_t index)`

Provides access to the buffer's data at the specified index.

- **`index`** --- The index of the element to access.

**Returns:** A reference to the element at the specified index.

### `inline const uint8_t& operator[](size_t index) const`

Provides const access to the buffer's data at the specified index.

- **`index`** --- The index of the element to access.

**Returns:** A const reference to the element at the specified index.

### `bool store(const uint8_t* data, size_t size)`

Stores the given data into the buffer.

- **`data`** --- A pointer to the data to be stored.
- **`size`** --- The size of the data to be stored.

**Returns:** True if the data was successfully stored, false otherwise.

### `inline bool fill(uint8_t value = 0)`

Fills the buffer with the specified value.

- **`value`** --- The value to fill the buffer with.

**Returns:** True if the buffer was successfully filled, false otherwise.

## Example

Allocates a resizable byte buffer and hands its storage to a callee as a span. resize() keeps the bytes already there but leaves the bytes it adds uninitialized, so fill() is what makes a grown buffer defined.

```cpp
// given: SReadOnlyByteSpan source
CBuffer work;
if (!work.resize(source.size + 16)) {
    return;
}

if (!work.fill(0x00)) {
    return;
}

SByteSpan out = work.toSpan();
const size_t copied = source.copyTo(out);

// work.size() is still source.size + 16 here: a buffer's size is the capacity it was given,
// never what a callee actually wrote into it.
if (copied != source.size) {
    work.clear();
}
```

---

*Reference generated from [`certpp/io/buffer.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/io/buffer.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

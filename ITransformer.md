# ITransformer

`#include <certpp/crypto/transform.hpp>` --- `certpp::crypto`

Interface for a generic cryptographic transformer.

## Methods

### `ITransformer()`

Default constructor.

### `virtual ~ITransformer() = default`

Virtual destructor.

### `inline size_t blockSize() const`

**Returns:** The block size for this transformer's operation.

### `virtual ERetCode transform(const SReadOnlyByteSpan& input, SByteSpan& output) = 0`

Feeds more input into this operation, producing however much output that input
completes. Call transformFinal() once all input has been fed in.

- **`input`** --- The next chunk of input (plaintext when encrypting, ciphertext when decrypting).
- **`output`** --- The buffer to receive whatever output this call produces.

**Returns:** ERET_OK on success; another ERetCode describing the failure otherwise.

### `virtual ERetCode transformFinal(SByteSpan& output) = 0`

Finalizes this operation once all input has been fed in via transform(), producing
any remaining output. Not usable again afterward.

- **`output`** --- The buffer to receive the final output.

**Returns:** ERET_OK on success; another ERetCode describing the failure otherwise.

## Example

Drives any transformer -- symmetric or asymmetric -- to completion through the base interface: transform() per input chunk, then exactly one transformFinal(). Each call narrows the span it wrote into, so advance by .size rather than by the capacity handed over.

```cpp
// given: const crypto::ITransformerPtr& transformer, const SReadOnlyByteSpan& input, const SByteSpan& output
SByteSpan step(output.data, output.size);
if (transformer->transform(input, step) != ERET_OK) {
    return;
}

size_t written = step.size;
SByteSpan rest(output.data + written, output.size - written);
if (transformer->transformFinal(rest) != ERET_OK) {
    return;
}

written += rest.size;

// written is the total output length; the transformer is not usable again.
```

---

*Reference generated from [`certpp/crypto/transform.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/transform.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# ISymmetricContext

`#include <certpp/crypto/sym.hpp>` --- `certpp::crypto`

Interface for symmetric cryptographic contexts.

## Methods

### `ISymmetricContext()`

Default constructor.

### `virtual ~ISymmetricContext() = default`

Virtual destructor.

### `inline void reset()`

Resets the context, clearing the key, initialization vector, and block size,
and calls the onReset() method for derived classes to handle additional cleanup.

### `inline void key(const ISymmetricKeyPtr& key, const CBuffer& iv)`

Sets the key and initialization vector for this context.

- **`key`** --- The key to set.
- **`iv`** --- The initialization vector to set.

### `inline const CBuffer& iv() const`

**Returns:** The initialization vector used by this context.

### `inline size_t sizeOfBlock() const`

**Returns:** The size of the block used by this context.

### `inline void padding(ESymPaddings padding)`

Selects how the final block is padded. The choice is read when
createEncrypter()/createDecrypter() builds a transformer, so it applies to every
transformer created afterwards and not to any created before.

Deliberately *not* cleared by reset() or key(), unlike the key, IV and block size:
padding is a mode choice rather than key material, and clearing it would mean
`padding(ESYMPAD_NONE)` followed by `key(...)` silently reverting to PKCS#7 -- which
would be a particularly quiet way to produce a ciphertext a peer rejects.

- **`padding`** --- The padding mode to use.

### `inline ESymPaddings padding() const`

**Returns:** This context's padding mode; ESYMPAD_PKCS7 unless padding() changed it.

### `virtual ERetCode createEncrypter(ISymmetricTransformerPtr& out) = 0`

Creates an encrypter transformer for this context.

- **`out`** --- The output parameter to receive the encrypter transformer.

**Returns:** ERET_OK on success; another ERetCode describing the failure otherwise.

### `virtual ERetCode createDecrypter(ISymmetricTransformerPtr& out) = 0`

Creates a decrypter transformer for this context.

- **`out`** --- The output parameter to receive the decrypter transformer.

**Returns:** ERET_OK on success; another ERetCode describing the failure otherwise.

## Example

Keys a context and reads back the block size the algorithm settled on. padding() is consulted when createEncrypter() builds a transformer, so set it before that call -- and it survives key() and reset() on purpose, so re-keying will not quietly revert it to PKCS#7.

```cpp
// given: const crypto::ISymmetricPtr& algo, const crypto::ISymmetricKeyPtr& key, const CBuffer& iv
crypto::ISymmetricContextPtr ctx = algo->createContext(key);
if (!ctx) {
    return;
}

ctx->key(key, iv);
if (ctx->sizeOfBlock() == 0) {
    return; // nothing usable was bound
}

crypto::ISymmetricTransformerPtr encrypter;
if (ctx->createEncrypter(encrypter) != ERET_OK) {
    return; // ERET_KEY_EMPTY with no key bound, or a wrongly sized IV
}

// A second transformer for the other direction shares this context's key and IV.
crypto::ISymmetricTransformerPtr decrypter;
if (ctx->createDecrypter(decrypter) != ERET_OK) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/sym.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/sym.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# ISymmetric

`#include <certpp/crypto/sym.hpp>` --- `certpp::crypto`

Interface for symmetric cryptographic algorithms.

## Methods

### `static ISymmetricPtr builtIn(ESymmetrics which)`

Retrieves a built-in symmetric algorithm instance.

- **`which`** --- The built-in algorithm to retrieve.

**Returns:** A shared pointer to the requested symmetric algorithm instance, or null if which isn't a known built-in algorithm.

### `ISymmetric()`

Default constructor.

### `virtual ~ISymmetric() = default`

Virtual destructor.

### `inline const TArray<SKeySizeSpec>& keySizes() const`

**Returns:** The legal key size specifications for this algorithm.

### `virtual ERetCode generateKey(ISymmetricKeyPtr& out, const SKeySizeSpec& keySize) const = 0`

Generates a new key for this algorithm with the specified key size.

- **`out`** --- The output parameter to receive the generated key.
- **`keySize`** --- The desired key size specification.

**Returns:** ERET_OK on success; another ERetCode describing the failure otherwise.

### `virtual ISymmetricKeyPtr createKey(const SReadOnlyByteSpan& keyData) const = 0`

Imports raw key material (e.g. supplied by a KDF, read from a file, or a known-answer
test vector) as a usable key for this algorithm.

- **`keyData`** --- The raw key bytes; its length must be one of keySizes() (in bytes).

**Returns:** The imported key, or null if keyData's length isn't a valid size for this algorithm.

### `inline ISymmetricKeyPtr createKey(const COctet& keyData) const`

Imports raw key material. See the SReadOnlyByteSpan overload.

- **`keyData`** --- The raw key bytes.

**Returns:** The imported key, or null if keyData's length isn't a valid size for this algorithm.

### `virtual ERetCode generateIV(const ISymmetricKeyPtr& key, CBuffer& out) const = 0`

Generates a new initialization vector (IV) for the given key.

- **`key`** --- The symmetric key for which to generate the IV.
- **`out`** --- The output parameter to receive the generated IV.

**Returns:** ERET_OK on success; another ERetCode describing the failure otherwise.

### `virtual ISymmetricContextPtr createContext(const ISymmetricKeyPtr& key) const = 0`

Creates a new symmetric cryptographic context for the given key.

- **`key`** --- The symmetric key to use for the context.

**Returns:** A shared pointer to the created symmetric context.

## Example

Obtains the built-in AES implementation from the factory, generates a key and an IV from it, and opens a context. generateIV() asks the algorithm for the right IV length rather than assuming it equals the block size.

```cpp
crypto::ISymmetricPtr aes = crypto::ISymmetric::builtIn(crypto::ESYM_AES);
if (!aes) {
    return;
}

crypto::ISymmetricKeyPtr key;
if (aes->generateKey(key, crypto::SKeySizeSpec(256)) != ERET_OK) {
    return;
}

CBuffer iv;
if (aes->generateIV(key, iv) != ERET_OK) {
    return;
}

crypto::ISymmetricContextPtr ctx = aes->createContext(key);
if (!ctx) {
    return;
}

ctx->key(key, iv);
```

---

*Reference generated from [`certpp/crypto/sym.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/sym.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

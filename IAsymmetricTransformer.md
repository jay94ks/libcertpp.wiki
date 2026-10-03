# IAsymmetricTransformer

`#include <certpp/crypto/asym.hpp>` --- `certpp::crypto` --- implements `ITransformer`

Interface for an asymmetric encryption/decryption operation in progress, produced by
IAsymmetricContext::createEncrypter()/createDecrypter(); never constructed directly.
Asymmetric encryption only ever operates on one block at a time, so encrypting/decrypting
is a transform()-repeatedly-then-transformFinal() session rather than a single call.

## Methods

### `IAsymmetricTransformer(const IAsymmetricContextPtr& context)`

Constructor.

- **`context`** --- The context this transformer was created from.

### `virtual ~IAsymmetricTransformer() = default`

Virtual destructor.

### `inline IAsymmetricContextPtr context() const`

**Returns:** The context this transformer was created from.

## Example

Encrypts with the context's bound public key. Asymmetric encryption works a block at a time, so it is a transform()-then-transformFinal() session; both narrow the span they wrote into, so advance by .size rather than by the capacity you handed over.

```cpp
// given: const crypto::IAsymmetricContextPtr& ctx, const SReadOnlyByteSpan& message
crypto::IAsymmetricTransformerPtr encrypter;
if (ctx->createEncrypter(encrypter) != ERET_OK) {
    return; // ERET_NOTSUP for an algorithm that only signs
}

TArray<uint8_t> ciphertext;
ciphertext.resize(encrypter->blockSize() * 2);

SByteSpan step(ciphertext.begin(), ciphertext.size());
if (encrypter->transform(message, step) != ERET_OK) {
    return;
}

SByteSpan rest(ciphertext.begin() + step.size, ciphertext.size() - step.size);
if (encrypter->transformFinal(rest) != ERET_OK) {
    return;
}

ciphertext.resize(step.size + rest.size);
```

---

*Reference generated from [`certpp/crypto/asym.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/asym.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

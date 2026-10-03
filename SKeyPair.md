# SKeyPair

`#include <certpp/crypto/keys.hpp>` --- `certpp::crypto`

A matched public/private key pair, as produced by IAsymmetric::generateKeyPair(). Each
half is used independently (via publicKey/privateKey), same as a key imported on its own
through IAsymmetric::createPublicKey()/createPrivateKey().

## Fields

- `IPublicKeyPtr publicKey`
- `IPrivateKeyPtr privateKey`

## Methods

### `SKeyPair() = default`

Default constructor; both halves null.

### `SKeyPair(IPublicKeyPtr publicKey, IPrivateKeyPtr privateKey)`

- **`publicKey`** --- The public half.
- **`privateKey`** --- The private half.

### `inline bool empty() const`

**Returns:** true if either half is null.

### `inline operator bool() const`

### `inline bool operator!() const`

### `inline int32_t compare(const SKeyPair& other) const`

Compares this key pair with another key pair.

- **`other`** --- The other key pair to compare with.

**Returns:** A negative value if this is less than other, zero if equal, positive if greater.

### `inline bool operator==(const SKeyPair& other) const`

Equality operator for key pairs.

- **`other`** --- The other key pair to compare with.

**Returns:** true if both the public and private keys are equal, false otherwise.

### `inline bool operator!=(const SKeyPair& other) const`

Inequality operator for key pairs.

- **`other`** --- The other key pair to compare with.

**Returns:** true if either the public or private keys are not equal, false otherwise.

## Example

Checks what generateKeyPair() produced before binding it: empty() is true if *either* half is null, which is what a failed generation leaves behind. The private half knows its own public half, so the two never need pairing by hand.

```cpp
// given: const crypto::IAsymmetricPtr& algo, crypto::SKeySize keySize
crypto::SKeyPair pair;
if (algo->generateKeyPair(keySize, pair) != ERET_OK || pair.empty()) {
    return;
}

crypto::IPublicKeyPtr derived = pair.privateKey->publicKey();
if (!derived || derived->compare(pair.publicKey) != 0) {
    return;
}

crypto::IAsymmetricContextPtr ctx = algo->createContext();
ctx->keyPair(pair);
```

---

*Reference generated from [`certpp/crypto/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/keys.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

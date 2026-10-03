# SKemKeyPair

`#include <certpp/crypto/keys.hpp>` --- `certpp::crypto`

A matched encapsulation/decapsulation key pair, as produced by IKem::generateKeyPair().
Mirrors SKeyPair exactly, for the KEM key family instead of the asymmetric one.

## Fields

- `IKemPublicKeyPtr publicKey`
- `IKemPrivateKeyPtr privateKey`

## Methods

### `SKemKeyPair() = default`

Default constructor; both halves null.

### `SKemKeyPair(IKemPublicKeyPtr publicKey, IKemPrivateKeyPtr privateKey)`

- **`publicKey`** --- The public half.
- **`privateKey`** --- The private half.

### `inline bool empty() const`

**Returns:** true if either half is null.

### `inline operator bool() const`

### `inline bool operator!() const`

### `inline int32_t compare(const SKemKeyPair& other) const`

Compares this key pair with another key pair.

- **`other`** --- The other key pair to compare with.

**Returns:** A negative value if this is less than other, zero if equal, positive if greater.

### `inline bool operator==(const SKemKeyPair& other) const`

Equality operator for key pairs.

- **`other`** --- The other key pair to compare with.

**Returns:** true if both the public and private keys are equal, false otherwise.

### `inline bool operator!=(const SKemKeyPair& other) const`

Inequality operator for key pairs.

- **`other`** --- The other key pair to compare with.

**Returns:** true if either the public or private keys are not equal, false otherwise.

## Example

Checks what generateKeyPair() produced before using it: empty() is true if either half is null. Mirrors SKeyPair for the KEM key family, which is deliberately separate -- a KEM has no sign()/verify() and no two-sided key agreement.

```cpp
// given: const crypto::IKemPtr& kem, crypto::SKeySize label
crypto::SKemKeyPair pair;
if (kem->generateKeyPair(label, pair) != ERET_OK || pair.empty()) {
    return;
}

crypto::IKemPublicKeyPtr derived = pair.privateKey->publicKey();
if (!derived || derived->compare(pair.publicKey) != 0) {
    return;
}

// Binding both halves lets this side encapsulate to itself and decapsulate.
crypto::IKemContextPtr ctx = kem->createContext();
ctx->keyPair(pair);
```

---

*Reference generated from [`certpp/crypto/keys.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/keys.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

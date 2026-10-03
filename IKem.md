# IKem

`#include <certpp/crypto/kem.hpp>` --- `certpp::crypto`

Interface for a key-encapsulation-mechanism (KEM) algorithm. Describes which key sizes it
accepts and acts as a factory for keys and contexts; performs no operations itself -- same
shape as IAsymmetric (crypto/asym.hpp), deliberately: see EKems's own doc comment
(crypto/keys.hpp) for why a KEM gets its own interface/key family instead of folding into
IAsymmetric, rather than repeating that reasoning on every mirrored member here.

## Methods

### `static IKemPtr builtIn(EKems which)`

Retrieves a built-in KEM algorithm instance.

- **`which`** --- The built-in algorithm to retrieve.

**Returns:** A shared pointer to the requested KEM algorithm instance.

### `IKem()`

Default constructor.

### `virtual ~IKem() = default`

Virtual destructor.

### `inline const TArray<SKeySizeSpec>& keySizes() const`

**Returns:** The legal key size specifications for this algorithm.

### `virtual ERetCode generateKeyPair(SKeySize keySize, SKemKeyPair& out) = 0`

Generates a new encapsulation/decapsulation key pair, validating it via
checkPrivateKey() before returning it. Unlike a direct checkPrivateKey() call, a
validation failure here is reported as ERET_AGAIN specifically (never
checkPrivateKey()'s own diagnostic code) -- generation is expected to be retried by
simply calling this again, so the caller only needs a "try again" signal, not *why*
the candidate was rejected. Mirrors IAsymmetric::generateKeyPair() exactly.

- **`keySize`** --- The key size to generate the pair at; must be one of keySizes().
- **`out`** --- Receives the new key pair; left empty (see SKemKeyPair::empty()) on failure.

**Returns:** ERET_OK on success; ERET_AGAIN if the freshly generated key failed checkPrivateKey()'s validation (the caller should simply call this again); another ERetCode describing any other failure.

### `virtual ERetCode checkPrivateKey(const IKemPrivateKeyPtr& key) const = 0`

Validates a private key's structure -- e.g., for a lattice-based algorithm, that its
stored public key is consistent with its private seed/secret and that every encoded
component falls within its algorithm-defined valid range. Called both internally by
generateKeyPair() (see its own doc comment for how it reports a failure here) and
directly by a caller that deserialized a key via createPrivateKey() and wants to
validate it before use. Mirrors IAsymmetric::checkPrivateKey() exactly.

- **`key`** --- The private key to validate; must have been created by this same algorithm instance (via generateKeyPair() or createPrivateKey()).

**Returns:** ERET_OK if key is valid; ERET_KEY_FORMAT if key wasn't created by this algorithm instance (wrong concrete type); ERET_KEY_ERROR if key is internally inconsistent (e.g. its linked public key is missing or of the wrong type); ERET_KEY_PARAM if key's own parameters/derived values fail a structural check.

### `virtual IKemPublicKeyPtr createPublicKey(const SReadOnlyByteSpan& keyData) const = 0`

Parses encapsulation-key material into a usable public key.

- **`keyData`** --- The public key material, in an algorithm-defined encoding.

**Returns:** The parsed public key, or null if keyData wasn't a valid encoding.

### `inline IKemPublicKeyPtr createPublicKey(const COctet& keyData) const`

Parses encapsulation-key material into a usable public key.

- **`keyData`** --- The public key material, in an algorithm-defined encoding.

**Returns:** The parsed public key, or null if keyData wasn't a valid encoding.

### `virtual IKemPrivateKeyPtr createPrivateKey(const SReadOnlyByteSpan& keyData) const = 0`

Parses decapsulation-key material into a usable private key.

- **`keyData`** --- The private key material, in an algorithm-defined encoding.

**Returns:** The parsed private key, or null if keyData wasn't a valid encoding.

### `inline IKemPrivateKeyPtr createPrivateKey(const COctet& keyData) const`

Parses decapsulation-key material into a usable private key.

- **`keyData`** --- The private key material, in an algorithm-defined encoding.

**Returns:** The parsed private key, or null if keyData wasn't a valid encoding.

### `virtual IKemContextPtr createContext() const = 0`

Creates a context for this algorithm's operations. Holds no key material until
IKemContext::keyPair()/keyPair() is called on it.

**Returns:** A new, key-less context.

## Example

Obtains a built-in KEM from the factory and generates a decapsulation key pair. ML-KEM's "key size" is its parameter-set label -- 768 means ML-KEM-768, not a modulus width -- and nothing between the three names is accepted.

```cpp
crypto::IKemPtr kem = crypto::IKem::builtIn(crypto::EKEM_MLKEM768);
if (!kem) {
    return;
}

crypto::SKemKeyPair pair;
if (kem->generateKeyPair(768, pair) != ERET_OK) {
    return; // ERET_AGAIN means retry; ERET_KEY_SIZE means the wrong label
}

if (kem->checkPrivateKey(pair.privateKey) != ERET_OK) {
    return;
}

crypto::IKemContextPtr ctx = kem->createContext();
ctx->keyPair(pair);
```

---

*Reference generated from [`certpp/crypto/kem.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/kem.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# IAsymmetric

`#include <certpp/crypto/asym.hpp>` --- `certpp::crypto`

Interface for an asymmetric cryptographic algorithm. Describes which key sizes it accepts
and acts as a factory for keys and contexts; performs no operations itself.

## Methods

### `static IAsymmetricPtr builtIn(EAsymmetrics which)`

Retrieves a built-in asymmetric algorithm instance.

- **`which`** --- The built-in algorithm to retrieve.

**Returns:** A shared pointer to the requested asymmetric algorithm instance.

### `IAsymmetric()`

Default constructor.

### `virtual ~IAsymmetric() = default`

Virtual destructor.

### `inline const TArray<SKeySizeSpec>& keySizes() const`

**Returns:** The legal key size specifications for this algorithm.

### `virtual ERetCode generateKeyPair(SKeySize keySize, SKeyPair& out) = 0`

Generates a new key pair, validating it via checkPrivateKey() before returning it.
Unlike a direct checkPrivateKey() call, a validation failure here is reported as
ERET_AGAIN specifically (never checkPrivateKey()'s own diagnostic code) -- generation
is expected to be retried by simply calling this again, so the caller only needs a
"try again" signal, not *why* the candidate was rejected.

- **`keySize`** --- The key size to generate the pair at; must be one of keySizes().
- **`out`** --- Receives the new key pair; left empty (see SKeyPair::empty()) on failure.

**Returns:** ERET_OK on success; ERET_AGAIN if the freshly generated key failed checkPrivateKey()'s validation (the caller should simply call this again); another ERetCode describing any other failure.

### `virtual ERetCode checkPrivateKey(const IPrivateKeyPtr& key) const = 0`

Validates a private key's structure -- e.g., for an elliptic-curve algorithm, that its
derived public point isn't the point at infinity, has coordinates within the field,
satisfies the curve equation, and belongs to the correct-order subgroup; for RSA/DSA,
the algorithm's own analogous domain-parameter/key consistency checks. Called both
internally by generateKeyPair() (see its own doc comment for how it reports a failure
here) and directly by a caller that deserialized a key via createPrivateKey() and
wants to validate it before use -- unlike generateKeyPair(), retrying isn't a coherent
response to a deserialized key failing validation, so this method reports *why* it
failed rather than ERET_AGAIN.

- **`key`** --- The private key to validate; must have been created by this same algorithm instance (via generateKeyPair() or createPrivateKey()).

**Returns:** ERET_OK if key is valid; ERET_KEY_FORMAT if key wasn't created by this algorithm instance (wrong concrete type); ERET_KEY_ERROR if key is internally inconsistent (e.g. its linked public key is missing or of the wrong type); ERET_KEY_PARAM if key's own parameters/derived values fail a structural check (e.g. an out-of-range scalar, an off-curve or wrong-subgroup public point, an RSA/DSA domain-parameter mismatch).

### `virtual IPublicKeyPtr createPublicKey(const SReadOnlyByteSpan& keyData) const = 0`

Parses public key material into a usable public key.

- **`keyData`** --- The public key material, in an algorithm-defined encoding.

**Returns:** The parsed public key, or null if keyData wasn't a valid encoding.

### `inline IPublicKeyPtr createPublicKey(const COctet& keyData) const`

Parses public key material into a usable public key.

- **`keyData`** --- The public key material, in an algorithm-defined encoding.

**Returns:** The parsed public key, or null if keyData wasn't a valid encoding.

### `virtual IPrivateKeyPtr createPrivateKey(const SReadOnlyByteSpan& keyData) const = 0`

Parses private key material into a usable private key.

- **`keyData`** --- The private key material, in an algorithm-defined encoding.

**Returns:** The parsed private key, or null if keyData wasn't a valid encoding.

### `inline IPrivateKeyPtr createPrivateKey(const COctet& keyData) const`

Parses private key material into a usable private key.

- **`keyData`** --- The private key material, in an algorithm-defined encoding.

**Returns:** The parsed private key, or null if keyData wasn't a valid encoding.

### `virtual IAsymmetricContextPtr createContext() const = 0`

Creates a context for this algorithm's operations. Holds no key material until
IAsymmetricContext::keyPair() is called on it.

**Returns:** A new, key-less context.

## Example

Obtains a built-in algorithm from the factory and generates a key pair at one of its advertised sizes. ERET_AGAIN is not a failure: the fresh candidate flunked its own validation, and the documented response is to call generateKeyPair() again.

```cpp
crypto::IAsymmetricPtr algo = crypto::IAsymmetric::builtIn(crypto::EASYM_P256);
if (!algo) {
    return;
}

crypto::SKeyPair pair;
ERetCode ret = ERET_AGAIN;
for (size_t i = 0; i < 8 && ret == ERET_AGAIN; ++i) {
    ret = algo->generateKeyPair(256, pair);
}

if (ret != ERET_OK) {
    return;
}

// A key that came in from the wire instead would want checkPrivateKey() run on it by hand;
// generateKeyPair() has already done that here.
```

---

*Reference generated from [`certpp/crypto/asym.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/asym.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*

# CChaCha20Poly1305

`#include <certpp/crypto/aeads/chacha20poly1305.hpp>` --- `certpp::crypto`

ChaCha20-Poly1305 AEAD (RFC 8439 2.8).

One instance is a keyed context: construct it once per key -- in a transport, once per
link direction -- and call `seal()`/`open()` per record with only the nonce changing.
Neither operation allocates, so a per-record cost is the cipher and the MAC and nothing
else.

**`out` may alias `in`.** Both operations are written to tolerate exact aliasing, which is
what lets a receiver decrypt a record where it already sits in its buffer. For `open()`
that needs care beyond the usual: the tag is computed over the *ciphertext*, so it is
verified before a single plaintext byte is written. A failed `open()` therefore leaves the
buffer untouched rather than half-overwritten with unauthenticated plaintext -- which
matters precisely because in-place use means the caller has nowhere else to keep it.

**A nonce must never repeat under one key.** Reusing one reveals the XOR of two
plaintexts and, worse, exposes the Poly1305 one-time key, after which tags can be forged.
The 96-bit nonce is the caller's to manage; a counter is the usual answer, and RFC 8439
4's guidance is worth reading before choosing anything else.

Three details of RFC 8439 2.8 are easy to get wrong and invisible to a round-trip test,
since each is self-consistent:

- the payload is encrypted from **block counter 1**, because counter 0 is spent deriving
  the Poly1305 key;
- the MAC covers `aad || pad16(aad) || ciphertext || pad16(ciphertext) || le64(|aad|) ||
  le64(|ciphertext|)`, where the padding closes a block rather than extending the message
  and the two lengths are 64-bit little-endian;
- the MAC is over the ciphertext, not the plaintext (encrypt-then-MAC).

## Constants

- `static constexpr size_t KEY_BYTES = 32` --- Key length in bytes.
- `static constexpr size_t NONCE_BYTES = 12` --- Nonce length in bytes (96 bits).
- `static constexpr size_t TAG_BYTES = 16` --- Authentication tag length in bytes.

## Methods

### `CChaCha20Poly1305()`

Constructs an unkeyed context; call reset() before use.

### `~CChaCha20Poly1305()`

Destructor; clears the key.

### `CChaCha20Poly1305(const CChaCha20Poly1305&) = delete`

### `CChaCha20Poly1305& operator=(const CChaCha20Poly1305&) = delete`

### `bool reset(const SReadOnlyByteSpan& key)`

Keys this context. May be called again to re-key.

- **`key`** --- Exactly KEY_BYTES.

**Returns:** true on success; false if the key is the wrong size.

### `bool keyed() const`

**Returns:** true if this context holds a key.

### `bool seal( const SReadOnlyByteSpan& nonce, const SReadOnlyByteSpan& aad, const SReadOnlyByteSpan& in, const SByteSpan& out, const SByteSpan& tag ) const`

Encrypts and authenticates.

- **`nonce`** --- Exactly NONCE_BYTES; must not repeat under this key.
- **`aad`** --- Additional data to authenticate but not encrypt; may be empty.
- **`in`** --- The plaintext.
- **`out`** --- Receives the ciphertext; exactly in.size bytes, and may alias in.
- **`tag`** --- Receives TAG_BYTES.

**Returns:** true on success; false on a size mismatch or if the context is unkeyed.

### `bool open( const SReadOnlyByteSpan& nonce, const SReadOnlyByteSpan& aad, const SReadOnlyByteSpan& in, const SReadOnlyByteSpan& tag, const SByteSpan& out ) const`

Verifies and decrypts.

The tag is checked first, in time that depends only on its length, and the plaintext
is written only if it matches -- so a false return leaves `out` untouched even when it
aliases `in`. Comparing the tag with `memcmp` instead would leak how much of a forged
tag was correct, which is enough to construct one byte by byte.

- **`nonce`** --- Exactly NONCE_BYTES.
- **`aad`** --- The additional data the sender authenticated; may be empty.
- **`in`** --- The ciphertext.
- **`tag`** --- The TAG_BYTES tag to verify.
- **`out`** --- Receives the plaintext; exactly in.size bytes, and may alias in.

**Returns:** true if the tag verified and the plaintext was written; false otherwise, with out left unmodified.

### `bool deriveOneTimeKey(const SReadOnlyByteSpan& nonce, const SByteSpan& out) const`

Derives the one-time Poly1305 key for a nonce (RFC 8439 2.6): the first 32 bytes of
the ChaCha20 block at counter 0.

Exposed because RFC 8439 2.6.2 publishes a test vector for it, and because the
derivation is the part a reader most wants to confirm independently. A caller
implementing the AEAD itself has no reason to need it.

- **`nonce`** --- Exactly NONCE_BYTES.
- **`out`** --- Exactly 32 bytes.

**Returns:** true on success.

## Example

Opens a received record in place. The tag is verified before a single plaintext byte is written, so a false return leaves the buffer holding the ciphertext exactly as it arrived -- and the comparison is already constant-time, so do not add a memcmp of your own.

```cpp
// given: const SReadOnlyByteSpan& key, uint64_t recordNumber, const SReadOnlyByteSpan& aad, const SByteSpan& record, const SReadOnlyByteSpan& tag
crypto::CChaCha20Poly1305 aead;
if (!aead.reset(key)) {
    return; // the key is exactly KEY_BYTES
}

// 96 bits is too short to pick at random; a per-record counter is the usual answer.
uint8_t nonce[crypto::CChaCha20Poly1305::NONCE_BYTES] = { 0 };
memcpy(nonce + 4, &recordNumber, sizeof(recordNumber));

SReadOnlyByteSpan nonceSpan(nonce, sizeof(nonce));
if (!aead.open(nonceSpan, aad, record, tag, record)) {
    return; // record still holds the ciphertext, untouched
}

// record now holds the plaintext, exactly as many bytes as the ciphertext was.
```

---

*Reference generated from [`certpp/crypto/aeads/chacha20poly1305.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/aeads/chacha20poly1305.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
